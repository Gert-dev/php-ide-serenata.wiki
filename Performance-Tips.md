Performance should be acceptable on most systems, but if you're on a slower system or wish to improve performance further, you can try the following things:

* Use PHP 7 for the indexer.
* Your temp folder is used for caching database access. Mounting it in memory (tmpfs) or using a RAMdisk may significantly improve performance.