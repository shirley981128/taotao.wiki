1. 修改maven的配置文件settings.xml中的localRepository 
`<localRepository>Z:\eclipse-jee-2018-12-R-win32-x86_64\eclipse-workspace\taotao\repository</localRepository>`
设置自动下载的jar包存储位置
2. 修改maven的配置文件settings.xml中的镜像
`<mirror>
     <id>nexus-aliyun</id>
     <mirrorOf>central</mirrorOf>
	 <name>Nexus aliyun</name>
	 <url>http://maven.aliyun.com/nexus/content/groups/public</url>
     </mirror>`
配置国内的阿里云镜像
3. 新建一个maven工程
`<groupId>shirley.usermanage</groupId>
  <artifactId>usermanage</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <packaging>war</packaging>`//SSM环境
4. 继承集中定义依赖版本号的maven
Import Existing Maven Projects ->parent
`<parent>
  <groupId>shirley.parent</groupId>
	<artifactId>parent</artifactId>
	<version>0.0.1-SNAPSHOT</version>
  </parent>`