## Key concepts

* Static publish of content - generating full-page versions of pages on disk after publish of a page
* Dynamic caching using path matching - generating a cached view of a page on-request, based on URL matching
* Regenerating cached data - rebuilding the cache for multiple URLs at a time


## Configuration

**Updating .htaccess**

All requests need to be routed through `simplecache/frontend-cache.php` instead of `main.php`. Change the line

`RewriteRule .* framework/main.php?url=%1&%{QUERY_STRING} [L]`

to 

`RewriteRule .* simplecache/frontend-cache.php?url=%1&%{QUERY_STRING} [L]`


**Environment variables**

Update your _ss_environment.php file to add details about the caching

```
define('USE_PROXY', true);

// defines configuration for the cache objects being used
define('PROXY_CONFIG_FILE', 'project/cache-config.php');

// the name of the static publisher cache  - serves pages from the after-publish cache
define('PROXY_PUBLISHER', 'publisher');    
// the name of the dynamic publisher cache
define('PROXY_DYNAMIC_PUBLISHER', 'dynamic_publisher');

// a comma separated list of cookies which if present will cause the cache to be bypassed
define('PROXY_BYPASS_COOKIES', 'SS_LOGGED_IN,bypassStaticCache');
```


