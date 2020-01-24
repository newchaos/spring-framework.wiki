## 主要内容:
*spring 本质就是一个bean的容器*
1. 配置文件的加载;  
    入口类：spring-beans.jar#XmlBeanFactory;  
    入口代码: BeanFactory bf = new XmlBeanFactory(new ClassPathResource("beanFactory.xml"));
2. bean的实例化和初始化;
    入口类: spring-beans.jar#BeanFactory;  
    入口代码: bf.getBean("username");
3. spring的扩展;
    入口类:ApplicationContext ctx = new ClassPathXmlApplicationContext("beanFactoryText.xml");
4. Aop的入口:
    入口配置: <aop:aspectj-autoproxy />
    入口类:AopNameSpaceHandler#init() 注册的上面的解析器;