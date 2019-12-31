## 主要内容:
*spring 本质就是一个bean的容器*
1. 配置文件的加载;  
    入口类：spring-beans.jar#XmlBeanFactory;  
    入口代码: BeanFactory bf = new XmlBeanFactory(new ClassPathResource("beanFactory.xml"));
2. bean的实例化和初始化;
    入口类: spring-beans.jar#BeanFactory;  
    入口代码: bf.getBean("username");
3. spring的扩展;