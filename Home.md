Welcome to the cache wiki!

This is distributed Spring Boot Cache based on Hazelcast and Caffeine.

To use, just add a configuration (for example) below:

`import io.kitonus.cache.distributed.CacheManagerConfigAdapter;`
`import io.kitonus.cache.distributed.CacheNameTree;`
`import io.kitonus.cache.distributed.TimeToLiveConfig;`

`@Configuration`
`@EnableCaching(proxyTargetClass=true)`
`public class EventManagerCacheConfig extends CacheManagerConfigAdapter{`

	@Override
	protected void configureCacheNameTree(CacheNameTree cacheNameTree) {
		cacheNameTree.addName("Event", Arrays.asList("User"));//define cache dependency
                                                                      //If User is evicted, Event will be evicted
	}

	@Override
	protected Collection<String> cacheNamesToPreInitialize() {
		return Arrays.asList("Event", "User");//Pre-initialization
	}

	@Override
	protected void applyItemTimeToLiveValues(TimeToLiveConfig ttlConfig) {
		ttlConfig.setDefaultTimeToLive(5, TimeUnit.MINUTES);//set default time to live
	}

`}`


And use @Cacheable (in read methods) and @CacheEvict (in write methods)
