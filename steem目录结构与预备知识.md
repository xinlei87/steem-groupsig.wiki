### steem 项目目录结构
tips:steem基于插件机制，某个节点具有的功能取决于其启动时，写在plugin这一项的要启动的插件，而且插件之间存在依赖关系，还有四个写死在代码里，一定会启动的插件比如：p2p,witness
- libraries/
  - appabse/:提供整体程序运行的框架，管理插件的生命，进行插件的配置，注册，运行，停止等。包含两个类application，plugin，一个命名空间appbase，application代表整个程序的运行，plugin则是一个抽象类，规定了所有插件具有的属性，被所有具体的插件类继承
  - chain/: 定义在数据中存储的对象以及与区块，数据库有关的操作
  - chainbase/:检查数据库的状态，对数据库状态进行更新，不用动
  - fc/: 这是git submodule引入的外部模块，一个基础工具库，提供了编程中会涉及到的异步，多线程，结构体序列化，反射等功能
  - net/:加点发现，链接
  - plugin/:各种插件的具体实现
  - protocol/:区块，交易，操作的结构的定义，（steem中的交易由多个操作（operation）构成，区块有头部和若干交易组成，头部还是交易的默克尔根以及时间戳等组成）
- steem系统交易的解析 [steem交易](https://lrita.github.io/2018/06/24/steemd-source-3/)

### c++预备知识
- lambda表达式：[c++的lambda表达式](https://www.jianshu.com/p/d686ad9de817)
- 智能指针：[智能指针](https://www.jianshu.com/p/e4919f1c3a28)
- 多线程与异步编程：[c++多线程](https://www.cnblogs.com/ittinybird/p/4820142.html)
- boost::multi_index库，为数据建立多重索引，使用不同的可以进行排序，其中涉及到红黑树，b/b+树
