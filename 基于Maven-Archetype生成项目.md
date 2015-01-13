1:从一个已有项目生成一个archetype

  打开CMD窗口，定位到项目的根目录，然后执行命令：**mvn archetype:create-from-project** 将会在target目录下生成generated-sources，然后进入generated-sources\archetype目录，执行命令**mvn install**。这样就在本地生成了一个archetype。