* @ConditionalOnClass({SpringTemplateEngine.class, SpringContextUtils.class})
    * Conditional that only matches when the specified classes are on the classpath.
    * classpath에 특정 클래스가 존재하면, 실행해준다.
    * http://docs.spring.io/spring-boot/docs/current/api/org/springframework/boot/autoconfigure/condition/ConditionalOnClass.html

* @AutoConfigureAfter(WebMvcAutoConfiguration.class)
    * Hint for that an auto-configuration should be applied after other specified auto-configuration classes.
    * http://docs.spring.io/spring-boot/docs/current/api/org/springframework/boot/autoconfigure/AutoConfigureAfter.html

* @ConditionalOnMissingBean(name = "thymeleafViewResolver")
    * Conditional that only matches when the specified bean classes and/or names are not already contained in the BeanFactory.
The condition can only match the bean definitions that have been processed by the application context so far and, as such, it is strongly recommended to use this condition on auto-configuration classes only. If a candidate bean may be created by another auto-configuration, make sure that the one using this condition runs after.
    *
http://docs.spring.io/spring-boot/docs/current/api/org/springframework/boot/autoconfigure/condition/ConditionalOnMissingBean.html

* @ConditionalOnProperty(name = "spring.thymeleaf3.enabled", matchIfMissing = true)
    * http://docs.spring.io/spring-boot/docs/current/api/org/springframework/boot/autoconfigure/condition/ConditionalOnProperty.html

* src/main/resources/META-INF/spring.factories
    * http://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-developing-auto-configuration.html


![](https://github.com/Junnie-Jobs/ImageRepository/blob/master/SpringBootRPG/%EA%B3%BC%EC%A0%9C.001.jpeg?raw=true)