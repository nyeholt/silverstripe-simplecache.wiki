## Key concepts

* Static publish of content - generating full-page versions of pages on disk after publish of a page
* Dynamic caching using path matching - generating a cached view of a page on-request, based on URL matching
* Cached Fragments - parts of the page that can be cached independently of the full page. 
* Regenerating cached data - rebuilding the cache for multiple URLs at a time


## Configuration

### SS extension

Add configuration such as

```
Page:
  extensions:
    - SimpleCachePublisherExtension
Controller:
  extensions:
    - SimpleCachePublisherExtension
```

### Updating .htaccess

All requests need to be routed through `simplecache/frontend-cache.php` instead of `main.php`. Change the line

`RewriteRule .* framework/main.php?url=%1&%{QUERY_STRING} [L]`

to 

`RewriteRule .* simplecache/frontend-cache.php?url=%1&%{QUERY_STRING} [L]`


###Environment variables

Update your _ss_environment.php file to add details about the caching

```
define('USE_PROXY', true);

// defines configuration for the cache objects being used
define('PROXY_CONFIG_FILE', 'project/cache-config.php');

// the name of the static publisher cache  - serves pages from the after-publish cache
define('PROXY_PUBLISHER', 'PublisherCache');    
// the name of the dynamic publisher cache
define('PROXY_DYNAMIC_PUBLISHER', 'DynamicPublisherCache');

// a comma separated list of cookies which if present will cause the cache to be bypassed
define('PROXY_BYPASS_COOKIES', 'SS_LOGGED_IN,bypassStaticCache');

// allow URLs containing GET variables to be cached
define('CACHE_ALLOW_GET_VARS', true);
```

### Cache configuration

In your configuration file, you can define three main elements

**SimpleCache::$cache_configs**

The list of individual cache objects, each can be stored differently, with different default expiries. An example is given below - of primary interest is the declaration for 'publisher' and 'dynamic_publisher' caches, as these must match the PROXY_PUBLISHER and PROXY_DYNAMIC_PUBLISHER elements defined in cache-config.php

```
SimpleCache::$cache_configs = array(
	'default' => array(
		'store_type' => 'SimpleFileBasedCacheStore',
		'store_options' => array(
			'silverstripe-cache/cache_store',
		),
		'cache_options' => array(
			'expiry' => 3600
		)
	),
	'PublisherCache' => array(
		'store_type' => 'SimpleFileBasedCacheStore',
		'store_options' => array(
			'publisher_cache',
		),
		'cache_options' => array(
			'expiry' => 8640000	
		)
	),
	'DynamicPublisherCache' => array(
		'store_type' => 'SimpleFileBasedCacheStore',
		'store_options' => array(
			'silverstripe-cache/dynamic_publisher',
		),
		'cache_options' => array(
			'expiry' => 3600	
		)
	),
	'FragmentCache' => array(
		'store_type' => 'SimpleFileBasedCacheStore',
		'store_options' => array(
			'silverstripe-cache/fragment_cache',
		),
		'cache_options' => array(
			'expiry' => 864000	
		)
	),
);
```

To retrieve any of the configured cache objects from code, you can then call

`$cache = SimpleCache::get_cache('PublisherCache');`

Alternatively (and recommended), you can also define the configuration in yml for access via the injector. Note that this configuration must match that defined in the `SimpleCache::$cache_configs` variable; at present the frontend proxy does not make use of the injector for retrieving caches. 

```
  FragmentCacheStore:
    class: SimpleFileBasedCacheStore
    constructor:
      - silverstripe-cache/fragment_cache
  # Make sure your PROXY_CONFIG file declares a cache called FragmentCache that
  # maps to the same location as defined here!
  FragmentCache:
    class: SimpleCache
    constructor:
      - %$FragmentCacheStore
    properties:
      # ten day expiry for cached fragments (ie something else will clear them)
      expiry: 864000
```

**$PROXY_CACHE_URLS**

A list of regex mappings for URLs that should be stored if requested.

```php
$PROXY_CACHE_URLS = array(
	'news/(\d+)/.*?$'	=> array(
		'default'	=> 7200,
		'tags'		=> array('news', 1),
	)
);
```

**NOTE - at bare minimum use the following**

```
$PROXY_CACHE_URLS = array(
    '.*'    => array(
        'default'   => 900,
    )
);

```


* The top level key is a regular expression applied to the requested URL. If the regex matches, the provided array is used as configuration on how to store the cached page. 
* 'default' indicates the default expiry time used for any URL that matches
* 'tags' key is an array of tags that are added to the cache for this key. Tags can be used from code to clear specific cache data. 

For example, a request to /news/2014/mystory would have a tag of '2014' applied to the cached entry, as would /news/2014/otherstory. From within your code, a call to `$cache->deleteByTag('2014')` would cause all those cache entries to be deleted. This is particularly useful for clearing the cache for dynamically generated pages. 


**$PROXY_CACHE_HOSTMAP**

A list of alternate hostnames that should have the same cached data returned for them if present in the top level key host. For the configuration 

```
$PROXY_CACHE_HOSTMAP = array(
	'mywebsite.com.au'	=> array(
		'www.mywebsite.com.au',
		'mywebsite.dev.local',
	),
);
```

assuming the cache is generated on the 'mywebsite.com.au' domain, any request for a path on www.mywebsite.com.au or website.dev.local will return the data cached for mywebsite.com.au. Note that the base tag is automatically converted to the actually requested domain for consistency. 




### Opt-in versus Opt-out caching

The module allows for two different modes when doing publishing based caching, allowing the authors to either Opt-in on a per-page basis, or explicitly opt out. Adding the following yml config


```
---
Name: simple_cache_config
After: simplecache
---
Injector:
  SimpleCachePublisher:
    properties:
      optInCaching: 1
```

will mean that by default, the page will _not_ be cached after publishing the item, unless the Settings -> Cache -> Cache this item checkbox is checked. 

Note that opt-in and opt-out caching has no effect on dynamic caching. 


### Disabling caching for certain pages / types

Certain page types (eg UserDefinedForm, MemberProfilePage) should not ever have their output cached, due to their interactive functionality. If you have other types that should not be cached, they can be configured as follows


```
---
Name: simple_cache_config
After: simplecache
---
Injector:
  SimpleCachePublisher:
    properties:
      excludeTypes:
        - UserDefinedForm
        - MemberProfilePage
        - RedirectorPage

```

By default, RedirectorPage and UserDefinedForm are NOT cached. 

In addition to this, a page type can declare the `canCache()` method, which gives a per-page code-level mechanism to determine whether the page should be cached. Returning `false` from this method will mean the page's contents will NOT be cached on publish. 


## Cache Fragments

A cache fragment is a way of declaring a section of a page that can be regenerated independently of the full page cache, and will be inserted into the cached page at request time. The main use case for this functionality is menus. 

In your template, use something like

`$CachedFragment(TemplateName)`

In this case, a template called "TemplateName" will be rendered in the context of the current page (or controller). The logic for what is actually output on the page is

* lookup cached contents from the FragmentCache
* if found, return data
* if no data, or flush=true, call `$context->renderWith(TemplateName)` 
* if we're on the _Live_ stage, store the returned data in the FragmentCache
* return data
* HOWEVER - if PROXY_CACHE_GENERATING is defined (either by dynamic caching or static publishing) a special comment is returned `<!--SimpleCache::TemplateNameKey,FragmentCache-->` 
* This comment is detected by the frontend cache layer, and replaced with the relevant data stored in the cache

In your Page class, define a `cacheFragments` method, which returns a list of all the template fragments used in templates. 

```
	public function cacheFragments() {
		return array(
			'MainMenu',
			'SiteFooter',
		);
	}
```

This is used after publishing a page to regenerate the contents of all cached fragments, to ensure the stored data is as up to date as possible. 

NOTE: The data presented in cached fragments should always strive to be the same regardless the class of user; data for it is only stored when viewing the _Live_ stage, but will take into account the permission if the user generating the cache, so avoid including items in the rendered content that are restricted class. 














