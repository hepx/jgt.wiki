1：从本地生成一个archetype

  打开CMD窗口，定位到项目的根目录，然后执行命令：**mvn archetype:create-from-project** 将会在target目录下生成generated-sources，然后进入generated-sources\archetype目录，执行命令：**mvn install**。这样就在本地生成了一个archetype。

2：从本地archetype创建一个项目

 打开CMD窗口，执行命令：**mvn archetype:generate -DarchetypeCatalog=local**，会一列出本地所有的archetype选择序号进行创建对应的项目。步骤如下
2.1. 选择对应序号的模板
2.2. groupId 如com.project
2.3. artifactId, 如demo
2.4. version, 如1.0.0-SNAPSHOT
2.5. package，如com.project.demo。