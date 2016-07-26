You can find here pre-indexed JQL databases of some popular open source projects. Just download the database files and open them with your favorite SQlite client:

* Spring framework: [download file](https://github.com/benas/jql/blob/master/jql-samples/spring-framework.db)
* Junit: [download file](https://github.com/benas/jql/blob/master/jql-samples/junit.db)
* EhCache: [download file](https://github.com/benas/jql/blob/master/jql-samples/ehcache.db)
* Hibernate: [download file](https://github.com/benas/jql/blob/master/jql-samples/hibernate.db)

# Examples:

#### 1. Find the longest class name in Hibernate:

![hibernate](https://cloud.githubusercontent.com/assets/1210553/17135858/282c723a-5332-11e6-9e9c-283c4496d2d2.png)

#### 2. Find methods with many parameters in Hibernate:

![hibernate](https://cloud.githubusercontent.com/assets/1210553/17136622/c58defc8-5336-11e6-9556-72cc47e1038a.png)

#### 3. Find interfaces with many methods in Spring:

![spring](https://cloud.githubusercontent.com/assets/1210553/17136159/097ba49e-5334-11e6-9f54-edd7ffe8abed.png)

#### 4. Spring has 106 "simple" classes:

```sql
SELECT name FROM CLASS WHERE name LIKE 'Simple%' and name NOT LIKE '%Test%';
```

<table>
<tr><td>SimpleMetadataAwareAspectInstanceFactory</td></tr>
<tr><td>SimpleAspectInstanceFactory</td></tr>
<tr><td>SimpleBeanFactoryAwareAspectInstanceFactory</td></tr>
<tr><td>SimpleAsyncUncaughtExceptionHandler</td></tr>
<tr><td>SimpleTraceInterceptor</td></tr>
<tr><td>SimpleBeanTargetSource</td></tr>
<tr><td>SimpleSpringBeanELResolver</td></tr>
<tr><td>SimpleAutowireCandidateResolver</td></tr>
<tr><td>SimpleBeanDefinitionRegistry</td></tr>
<tr><td>SimpleInstantiationStrategy</td></tr>
<tr><td>SimpleSecurityContextProvider</td></tr>
<tr><td>SimpleConstructorNamespaceHandler</td></tr>
<tr><td>SimplePropertyNamespaceHandler</td></tr>
<tr><td>SimpleTypeConverter</td></tr>
<tr><td>SimpleCacheErrorHandler</td></tr>
<tr><td>SimpleCacheResolver</td></tr>
<tr><td>SimpleKey</td></tr>
<tr><td>SimpleKeyGenerator</td></tr>
<tr><td>SimpleCacheManager</td></tr>
<tr><td>SimpleValueWrapper</td></tr>
<tr><td>SimpleApplicationEventMulticaster</td></tr>
<tr><td>SimpleLocaleContext</td></tr>
<tr><td>SimpleTimeZoneAwareLocaleContext</td></tr>
<tr><td>SimpleThreadScope</td></tr>
<tr><td>SimpleRemoteSlsbInvokerInterceptor</td></tr>
<tr><td>SimpleInstrumentableClassLoader</td></tr>
<tr><td>SimpleLoadTimeWeaver</td></tr>
<tr><td>SimpleThrowawayClassLoader</td></tr>
<tr><td>SimpleReflectiveMBeanInfoAssembler</td></tr>
<tr><td>SimpleJndiBeanFactory</td></tr>
<tr><td>SimpleHttpServerFactoryBean</td></tr>
<tr><td>SimpleTriggerContext</td></tr>
<tr><td>SimpleTheme</td></tr>
<tr><td>SimpleSpringBeforeAdvice</td></tr>
<tr><td>SimpleBeanImpl</td></tr>
<tr><td>SimpleBeforeAdviceAdapter</td></tr>
<tr><td>SimpleBeforeAdviceImpl</td></tr>
<tr><td>SimpleBeforeAdviceInterceptor</td></tr>
<tr><td>SimpleConstructorArgBean</td></tr>
<tr><td>SimpleComponent</td></tr>
<tr><td>SimpleConfig</td></tr>
<tr><td>SimpleBean</td></tr>
<tr><td>SimpleMapScope</td></tr>
<tr><td>SimpleNamingContext</td></tr>
<tr><td>SimpleNamingContextBuilder</td></tr>
<tr><td>SimpleExceptionCacheResolver</td></tr>
<tr><td>SimpleMailMessage</td></tr>
<tr><td>SimpleThreadPoolTaskExecutor</td></tr>
<tr><td>SimpleTriggerFactoryBean</td></tr>
<tr><td>SimpleCommandLineArgsParser</td></tr>
<tr><td>SimpleCommandLinePropertySource</td></tr>
<tr><td>SimpleAliasRegistry</td></tr>
<tr><td>SimpleAsyncTaskExecutor</td></tr>
<tr><td>SimpleMetadataReader</td></tr>
<tr><td>SimpleMetadataReaderFactory</td></tr>
<tr><td>SimpleIdGenerator</td></tr>
<tr><td>SimpleNamespaceContext</td></tr>
<tr><td>SimpleSaxErrorHandler</td></tr>
<tr><td>SimpleTransformErrorListener</td></tr>
<tr><td>SimpleJdbcCall</td></tr>
<tr><td>SimpleJdbcInsert</td></tr>
<tr><td>SimpleDriverDataSourceFactory</td></tr>
<tr><td>SimpleConnectionHandle</td></tr>
<tr><td>SimpleDriverDataSource</td></tr>
<tr><td>SimpleNativeJdbcExtractor</td></tr>
<tr><td>SimpleRowCountCallbackHandler</td></tr>
<tr><td>SimpleJmsListenerContainerFactory</td></tr>
<tr><td>SimpleJmsListenerEndpoint</td></tr>
<tr><td>SimpleMessageListenerContainer</td></tr>
<tr><td>SimpleMessageConverter</td></tr>
<tr><td>SimpleJmsHeaderMapper</td></tr>
<tr><td>SimpleMessageConverter</td></tr>
<tr><td>SimpleBrokerMessageHandler</td></tr>
<tr><td>SimpleBrokerRegistration</td></tr>
<tr><td>SimpleNamingContext</td></tr>
<tr><td>SimpleNamingContextBuilder</td></tr>
<tr><td>SimpleRequestExpectationManager</td></tr>
<tr><td>SimpleRecordOperation</td></tr>
<tr><td>SimpleBootstrapContext</td></tr>
<tr><td>SimpleTaskWorkManager</td></tr>
<tr><td>SimpleTransactionFactory</td></tr>
<tr><td>SimpleTransactionScope</td></tr>
<tr><td>SimpleTransactionStatus</td></tr>
<tr><td>SimpleBufferingAsyncClientHttpRequest</td></tr>
<tr><td>SimpleBufferingClientHttpRequest</td></tr>
<tr><td>SimpleClientHttpRequestFactory</td></tr>
<tr><td>SimpleClientHttpResponse</td></tr>
<tr><td>SimpleStreamingAsyncClientHttpRequest</td></tr>
<tr><td>SimpleStreamingClientHttpRequest</td></tr>
<tr><td>SimpleHessianServiceExporter</td></tr>
<tr><td>SimpleHttpInvokerRequestExecutor</td></tr>
<tr><td>SimpleHttpInvokerServiceExporter</td></tr>
<tr><td>SimpleHttpServerJaxWsServiceExporter</td></tr>
<tr><td>SimpleJaxWsServiceExporter</td></tr>
<tr><td>SimpleSessionStatus</td></tr>
<tr><td>SimpleUrlHandlerMapping</td></tr>
<tr><td>SimpleHandlerAdapter</td></tr>
<tr><td>SimpleResultHandler</td></tr>
<tr><td>SimpleMappingExceptionResolver</td></tr>
<tr><td>SimpleServletHandlerAdapter</td></tr>
<tr><td>SimpleServletPostProcessor</td></tr>
<tr><td>SimpleUrlHandlerMapping</td></tr>
<tr><td>SimpleControllerHandlerAdapter</td></tr>
<tr><td>SimpleSpringPreparerFactory</td></tr>
<tr><td>SimpleWebApplicationContext</td></tr>
<tr><td>SimpleFloatEditor</td></tr></table>