1、jar包冲突的本质
2、原因
3、解决办法：
4、有效避免
5、实例：
1、jar包冲突的本质
         a 、同一个Jar包出现了多个不同版本

         b、同一个类出现在多个不同Jar包中

2、原因
    第一种：maven仲裁机制

优先按照依赖管理<dependencyManagement>元素中指定的版本声明进行仲裁，此时下面的两个原则都无效了
若无版本声明，则按照“短路径优先”的原则（Maven2.0）进行仲裁，即选择依赖树中路径最短的版本
若路径长度一致，则按照“第一声明优先”的原则进行仲裁，即选择POM中最先声明的版本
然而这种仲裁机制得出来的结果往往不是我们所想要的。
 第二种：Jar包的加载顺序           
             1、Jar包所处的加载路径，或者换个说法就是加载该Jar包的类加载器在JVM类加载器树结构中所处层级。由于JVM类加载的双亲委派机制，层级越高的类加载器越先加载其加载路径下的类，顾名思义，引导类加载器（bootstrap ClassLoader，也叫启动类加载器）是最先加载其路径下Jar包的，其次是扩展类加载器（extension ClassLoader），再次是系统类加载器（system ClassLoader，也就是应用加载器appClassLoader），Jar包所处加载路径的不同，就决定了它的加载顺序的不同。
            
            2、文件系统的文件加载顺序。这个因素很容易被忽略，而往往又是因环境不一致而导致各种诡异冲突问题的罪魁祸首。因tomcat、resin等容器的ClassLoader获取加载路径下的文件列表时是不排序的，这就依赖于底层文件系统返回的顺序，那么当不同环境之间的文件系统不一致时，就会出现有的环境没问题，有的环境出现冲突。例如，对于Linux操作系统，返回顺序则是由iNode的顺序来决定的，如果说测试环境的Linux系统与线上环境不一致时，就极有可能出现典型案例：测试环境怎么测都没问题，但一上线就出现冲突问题，规避这种问题的最佳办法就是尽量保证测试环境与线上一致。
                定位：查看jvm的加载路径 使用-XX:+TraceClassPaths或者在服务器上执行jinfo时，都能得到classpath包含的jar包
                打印机器的inode
                查看了咱们的线上环境和测试环境，文件系统都是ext4，具体inode顺序为什么不一样，还需要看一下linux的文件写入顺序。

3、解决办法：
            问题一：
如果有异常堆栈信息，根据错误信息即可定位导致冲突的类名，然后在eclipse中CTRL+SHIFT+T或者在idea中CTRL+N就可发现该类存在于多个依赖Jar包中
若步骤1无法定位冲突的类来自哪个Jar包，可在应用程序启动时加上JVM参数-verbose:class或者-XX:+TraceClassLoading，日志里会打印出每个类的加载信息，如来自哪个Jar包
定位了冲突类的Jar包之后，通过mvn dependency:tree -Dverbose -Dincludes=<groupId>:<artifactId>查看是哪些地方引入的Jar包的这个版本
确定Jar包来源之后，如果是第一类Jar包冲突，则可用<excludes>排除不需要的Jar包版本或者在依赖管理<dependencyManagement>中申明版本；若是第二类Jar包冲突，如果可排除，则用<excludes>排掉不需要的那个Jar包，若不能排，则需考虑Jar包的升级或换个别的Jar包。当然，除了这些方法，还可以从类加载器的角度来解决该问题，可参考博文——如果jar包冲突不可避免，如何实现jar包隔离，其思路值得借鉴。
 问题二：
第二类Jar包冲突，且冲突的Jar包又无法排除时，问题变得相当棘手，这时候要处理该冲突问题就需要较大成本了，所以，最好的方式是在冲突发生之前能有效地规避之！
4、有效避免
       问题一：<dependencyManagement>，对依赖Jar包进行统一版本管理，一劳永逸。通常的做法是，在parent模块的pom文件中尽可能地声明所有相关依赖Jar包的版本，并在子pom中简单引用该构件即可。

       问题二：

                 在最终需要打包运行的应用模块pom中，引入maven-enforcer-plugin的依赖，在build阶段即可发现问题，并解决它。比如对于具有parent pom的多模块项目，需要将插件依赖声明在应用模块的pom中。这里有童鞋可能会疑问，为什么不把插件依赖声明在parent pom中呢？那样依赖它的应用子模块岂不是都能复用了？这里之所以强调“打包运行的应用模块pom”，是因为冲突检测针对的是最终集成的应用，关注的是应用运行时是否会出现冲突问题，而每个不同的应用模块，各自依赖的Jar包集合是不同的，由此而产生的<ignoreClasses>列表也是有差异的，因此只能针对应用模块pom分别引入该插件。
5、实例：
 

加入上面配置后 执行mvn validate

 

<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-enforcer-plugin</artifactId>
  <version>3.0.0-M1</version>
  <executions>
    <execution>
      <id>enforce</id>
      <configuration>
        <rules>
          <dependencyConvergence/>
        </rules>
      </configuration>
      <goals>
        <goal>enforce</goal>
      </goals>
    </execution>
  </executions>
  <dependencies>
    <dependency>
      <groupId>org.codehaus.mojo</groupId>
      <artifactId>extra-enforcer-rules</artifactId>
      <version>1.0-beta-6</version>
    </dependency>
  </dependencies>
</plugin>
 

jar 包冲突检测结果

[WARNING]
Dependency convergence error for com.meituan.service.mobile:groupgeo:0.4.1.24 paths to dependency are:
+-com.sankuai.meituan:mtdeal2-sh-api:1.4.13
  +-com.sankuai.meituan:mtdeal2-core-biz:1.1.0
    +-com.meituan.service.mobile:groupgeo:0.4.1.24
and
+-com.sankuai.meituan:mtdeal2-sh-api:1.4.13
  +-com.sankuai.meituan:mtdeal2-core-biz:1.1.0
    +-com.meituan.service.mobile:groupgeo:0.4.1.24
      +-com.meituan.service.mobile:groupgeo:0.3.18.2-SNAPSHOT
 
[WARNING]
Dependency convergence error for com.meituan.mtrace:idl-mtrace:1.1.6 paths to dependency are:
+-com.sankuai.meituan:mtdeal2-sh-api:1.4.13
  +-com.sankuai.meituan:mtdeal2-core-biz:1.1.0
    +-com.dianping.dpsf:dpsf-net:2.9.10
      +-com.meituan.mtrace:idl-mtrace:1.1.6
and
+-com.sankuai.meituan:mtdeal2-sh-api:1.4.13
  +-com.meituan.mtrace:mtrace:1.1.5
    +-com.meituan.mtrace:idl-mtrace:1.1.4
 



 

 

 类名重复的检测：
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-enforcer-plugin</artifactId>
    <version>3.0.0-M1</version>
    <executions>
        <execution>
            <id>enforce-ban-duplicate-classes</id>
            <goals>
                <goal>enforce</goal>
            </goals>
            <configuration>
                <rules>
                    <banDuplicateClasses>
                        <ignoreClasses>
                            <ignoreClass>javax.*</ignoreClass>
                            <ignoreClass>com.sun.*</ignoreClass>
                            <ignoreClass>org.*</ignoreClass>
                        </ignoreClasses>
                              <findAllDuplicates>true</findAllDuplicates>
                    </banDuplicateClasses>
                </rules>
                <fail>true</fail>
            </configuration>
        </execution>
    </executions>
    <dependencies>
        <dependency>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>extra-enforcer-rules</artifactId>
            <version>1.0-beta-6</version>
        </dependency>
    </dependencies>
</plugin>
 

 



代码中查看结果：



 

总结：通过插件检测出来的jar包冲突和类冲突比较多。对于jar包冲突的我们尽量在parent里制定版本，对于类冲突的如果是大量重名的基本上实现是一样的，存量的统一检查一遍放到ignore里，增量的一眼就能看出来。

 

  参考文章
 https://www.cnblogs.com/saaav/p/7716179.html
   http://www.jianshu.com/p/100439269148
http://maven.apache.org/enforcer/maven-enforcer-plugin/

