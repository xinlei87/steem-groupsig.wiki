### 环境配置
群签名的密码学方案使用pbc库实现，因此，需要现在主机上配置pbc的运行环境
1. 安装pbc依赖库：m4, flex, bison
    ```
        sudo apt install m4
        sudo apt install flex
        sudo apt install bison
    ```
2. 安装gmp
    [gmp下载地址](https://gmplib.org/)
    下载完成后，解压，进入文件夹中
    ```
        ./configure --prefix=/usr #与steem依赖的其他库的安装位置的一致
        make 
        sudo make install
    ```
3. 安装pbc
    [pbc下载地址](https://crypto.stanford.edu/pbc/)
    下载完成后，解压，进入文件夹中
    ```
        ./configure --prefix = /usr
        make
        sudo make install
    ```
### 群签名的插件的添加
1. 创建目录结构
```
    cd steem/libraries/plugins/
    mkdir group_signature
```
    按照如下目录结构，创建相应的文件
```
    group_signature
    ├── CMakeLists.txt
    ├── group_signature.cpp
    ├── include
    │   └── steem
    │       └── plugins
    │           └── group_signature
    │               ├── group_signature.hpp
    │               ├── group_signature_object.hpp
    │               └── group_signature_plugin.hpp
    ├── plugin.json
    └── tree.txt
```
2. 文件内容及功能
   1. plugin.json:
   ```
   {
    "plugin_name": "group_signature",
    "plugin_namespace": "group_signature",
    "plugin_project": "group_signature_plugin"
   }
   ```
   2. CMakeLists.txt
   ```
   file(GLOB HEADERS "include/steem/plugins/group_signature/*.hpp")

    add_library( group_signature_plugin
                group_signature.cpp
                #  block_producer.cpp
                ${HEADERS}
            )
    
    target_link_libraries( group_signature_plugin chain_plugin rc_plugin appbase steem_chain steem_utilities steem_utilities -lpbc -lgmp )   #添加编译参数 -lpbc -lgmp,否则无法正常使用pbc库和gmp库

    target_include_directories( group_signature_plugin PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include" )

    if( CLANG_TIDY_EXE )
    set_target_properties(
        group_signature_plugin PROPERTIES
        CXX_CLANG_TIDY "${DO_CLANG_TIDY}"
    )
    endif( CLANG_TIDY_EXE )

    install( TARGETS
    group_signature_plugin

    RUNTIME DESTINATION bin
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    )
    ```
    2. group_signature_plugin.hpp
    steem系统中插件的共同方法的定义，定义插件的名称，所依赖的其他插件
    ```
    #pragma once

    #include<steem/chain/steem_fwd.hpp>
    #include<steem/plugins/group_signature/group_signature_plugin.hpp>
    #include<appbase/application.hpp>

    #define STEEM_GROUP_SIGNATURE_PLUGIN_NAME "group_signature"

    namespace steem { namespace plugins { namespace group_signature{
    namespace bpo = boost::program_options;

    namespace detail{class group_signature_plugin_impl;}
    using namespace appbase;


    class group_signature_plugin : public plugin<group_signature_plugin>{

        public:

            group_signature_plugin();

            ~group_signature_plugin();

            APPBASE_PLUGIN_REQUIRES()

            // 读取配置文件中关于该插件的设置
            virtual void set_program_options(bpo::options_description &,
                                        bpo::options_description &config_file_options) override;
            

            static const std:: string &name(){
                static std::string name = STEEM_GROUP_SIGNATURE_PLUGIN_NAME;
                return name;
            }

            virtual void plugin_initialize(const boost::program_options::variables_map& options) override;
            virtual void plugin_startup() override;
            virtual void plugin_shutdown() override;
        // private:
            std::unique_ptr< detail::group_signature_plugin_impl >my;
            
    };

    } } }
    ```

    每个插件的具体功能定义在插件对应的impl类中，即上段代码中指针my 指向的类，上述类中成员函数的执行顺序为`void set_program_options` -->`plugin_initialize` --> `plugin_startup` --> `plugin_shutdown`， `my`指针一般在`plugin_initialize`函数中初始化
    
    3. group_signature.hpp
    定义group_signature_impl类，定义group_signature_plugin实际具有的各种方法，以及记录相关参数的变量
    ```
    #pragma once

    #include <steem/plugins/group_signature/group_signature_object.hpp>
    #include<iostream>
    #include <vector>
    namespace steem{ namespace plugins { namespace group_signature{

    namespace detail {
        class group_signature_plugin_impl
        {
        private:
            /* data */

        public:
            int N;//管理员的数量
            int K;//门限
            int number;//本节点的编号，从0开始
            
            gsktype* gsk; // 本节点的gsk
            element_t vk; // 本节点的vk 

            mpktype *mpk; // 节点的mpk，所有节点的mpk均相同
            pairing_t pairing; //pbc 使用的生成群的参数

            element_t GID; // 论文中的 G(GrepID)
            element_t* Ei = NULL; // vss中的秘钥分享的证明 Ei
            element_t* g_alpha_i; // 本节点的以及收到的其他节点广播的 g_alpha_i, 用于生成公钥h1 --> g_alpha 

            std::string vk_string; // 向其他节点广播的vk 

            std::vector<std::string> si_string; // 向其他节点发送的vss秘钥分享
            std::vector<std::string> ti_string; 
            std::vector<std::string> Ei_string;

            std::vector<std::string> si_string_received; // 收到的其他节点发送的si
            std::vector<std::string> ti_string_received; // 收到的其他节点发送的ti
            std::vector<std::string> g_alpha_i_string_received; // 收到的其他节点发送的g_alpha_i 


            group_signature_plugin_impl();
            ~group_signature_plugin_impl();

            void L(element_t* selected, int index, element_t *l); // 生成编号的index（从0开始）的节点的拉格朗日系数
            bool VerifyShare(std::string Si_string, std::string Ti_string, std::vector<std::string> Ei_string);// 验证收到的其他节点秘钥分享是否合法
            void GenSiTi(element_t *F, element_t *temp); // 生成秘钥分享si,ti
            void EiGen(element_t *F, element_t *G, int threshold, element_t *temp); // 生成用于验证秘钥分享的Ei
            void SharesGen(element_t *s_ptr, element_t *t_ptr, element_t *E_ptr); // 调用上面的两个函数
            void FGGen(element_t s, int threshold, element_t *temp); // 生成秘钥分享时需要的函数的随机系数
            void GrpSetup(element_t alpha, element_t r1); // 生成gsk，vk
            void Extract_administrator(element_t UID, usktype *usk); // 用户注册，为用户生成秘钥
            void openkey(const char* e1, const char* e2, oktype *ok); // open, 生成ok1，ok2
            bool Verify(element_t m, signaturetype *sig); // 签名验证
            bool VerifyPOK(signaturetype *sig); //验证签名中的pok， 被Verify函数调用
            bool open(char * userID, const char * lameda,element_t e); // 验证userID是否是论文的作者
            void mpkGen(); // 对所有收到的si，ti，求和，生成alpha_i, r_i 
            void g_alphaGen(); // 根据收到的其他节点广播的 vk, 生成mpk 中的h1

            bool VerifyShareSelf(element_t Si, element_t Ti, element_t *Ei, int threshold, int i); // 测试函数，验证自己生成的秘钥分享是否合法


        };

    }

    } } }
    ```
    3. group_signature.hpp
    pbc 库中的element必须经过定义，初始化后才能进行赋值，运算，使用完成后必须释放空间
    例如：产生一个G1群上的随机数
    ```
        element_t r;
        elemene_init_G1(r, pairing);
        element_random(r);
    ```
    因此在该文件中定义了一下宏函数，帮助完成变量的声明，初始化，例如：
    ```
        #define G1_ELEMENT_ARRAY(var, n, p)    \
        element_t *var = new element_t[n]; \
        for (int i = 0; i < n; i++)        \
        {                                  \
            element_init_G1(var[i], p);    \
        }
    ```
    生成一个包含n个G1群上的变量的数组
    pairing 是一个pairing_t 类型的变量
    ```
        char params[] = {"type a\n\
    q 8780710799663312522437781984754049815806883199414208211028653399266475630880222957078625179422662221423155858769582317459277713367317481324925129998224791\n\
    h 12016012264891146079388821366740534204802954401251311822919615131047207289359704531102844802183906537786776\n\
    r 730750818665451621361119245571504901405976559617\n\
    exp2 159\n\
    exp1 107\n\
    sign1 1\n\
    sign0 1\n"};
        pairing_init_set_str(my->pairing, (const char *)params);
    ```
    注意：params是一个带格式的字符串，必须添加\n,下一行必须顶格，表示基于哪条椭圆曲线产生群

   4. group_signature.cpp定了插件中各个函数的具体定义，具体函数的作用，见代码中的注释
3. 使用make命令编译代码，在config.ini文件的plugin字段，增加 group_signature,则系统启动时会加载group_signature插件


### jsonrpc调用的群签名借口的实现
增加一个可使用jsonrpc调用的接口，相当于增加一个API类型的插件
1. 目录结构
```
    cd steem/libraries/plugins/apis/
    mkdir group_signature_api
```
    按照如下目录结构，增加相应的文件
```
    group_signature_api
    ├── CMakeLists.txt
    ├── group_signature_api.cpp
    ├── group_signature_api_plugin.cpp
    ├── include
    │   └── steem
    │       └── plugins
    │           └── group_signature_api
    │               ├── group_signature_api.hpp
    │               └── group_signature_api_plugin.hpp
    └── plugin.json
```
2. 文件内容及功能
   1. plugin.json
    ```
        {
        "plugin_name": "group_signature_api",
        "plugin_namespace": "group_signature",
        "plugin_project": "group_signature_api_plugin"
        }
    ```
   2. CMakeLists.txt
    仿照其他api插件的即可，只是要在target_link_libraries 中增加 group_signature_plugin
    ```
        target_link_libraries( group_signature_api_plugin group_signature_plugin  json_rpc_plugin )
    ```
   3. group_signature_api_plugin.hpp
   ```
        #pragma once
        #include <steem/chain/steem_fwd.hpp>

        #include <steem/plugins/json_rpc/json_rpc_plugin.hpp>

        #include <steem/plugins/group_signature/group_signature_plugin.hpp>

        #include <appbase/application.hpp>

        #define STEEM_GROUP_SIGNATURE_API_PLUGIN_NAME "group_signature_api"

        namespace steem { namespace plugins { namespace group_signature {
            using namespace appbase;

            class group_signature_api_plugin : public appbase::plugin< group_signature_api_plugin >
            {
                public:
                APPBASE_PLUGIN_REQUIRES( #指明依赖的插件，json_rpc_plugin是必须写的
                    (steem::plugins::group_signature::group_signature_plugin)
                    (steem::plugins::json_rpc::json_rpc_plugin)
                    )

                group_signature_api_plugin();
                virtual ~group_signature_api_plugin();

                static const std::string& name() { static std::string name = STEEM_GROUP_SIGNATURE_API_PLUGIN_NAME; return name; }

                virtual void set_program_options( options_description& cli, options_description& cfg ) override;

                virtual void plugin_initialize( const variables_map& options ) override;
                virtual void plugin_startup() override;
                virtual void plugin_shutdown() override; 

                std::shared_ptr< class group_signature_api > api; #注意类型是shared_ptr
        };
        } } }
    ```
    4. group_signature_api.hpp
    定义每个api的参数以及返回值
    ```
        #pragma once
        #include <steem/plugins/json_rpc/utility.hpp>
        #include<steem/plugins/json_rpc/json_rpc_plugin.hpp>
        #include<steem/plugins/group_signature/group_signature.hpp>

        #include <steem/protocol/types.hpp>

        #include <fc/optional.hpp>
        #include <fc/variant.hpp>
        #include <fc/vector.hpp

        namespace steem { namespace plugins { namespace group_signature {
            namespace detail
            {
                class group_signature_api_impl;
            };

            struct extract_args {
                string userID; 
            };
            
            struct extract_return {
                string b0,b3,b4,b5;
            };

            

        typedef steem::plugins::json_rpc:: void_type get_vk_args; //参数为空 
        typedef steem::plugins::json_rpc:: void_type get_pk_args;

            struct get_vk_return { //get_vk的返回值
                string vk;
            };
            struct get_pk_return{
                string pk;
            };
            struct get_ok_args {
                string e1;
                string e2;
            };
            struct get_ok_return {
                string ok1;
                string ok2;
            };

            class group_signature_api {
                public:
                group_signature_api();
                ~group_signature_api();

                DECLARE_API ( (extract) (get_vk) (get_pk) (get_ok) )

                private:
                std::unique_ptr< detail::group_signature_api_impl > my;
            };

        } } }

        FC_REFLECT( steem::plugins::group_signature::get_ok_args, (e1)(e2) )  // 添加到steem系统的反射中
        FC_REFLECT( steem::plugins::group_signature::get_vk_return, (vk) )
        FC_REFLECT( steem::plugins::group_signature::get_pk_return, (pk) )

        FC_REFLECT( steem::plugins::group_signature::get_ok_return, (ok1)(ok2) )
        FC_REFLECT( steem::plugins::group_signature::extract_args, (userID))
        FC_REFLECT( steem::plugins::group_signature::extract_return,(b0)(b3)(b4)(b5))
    ```
    5. group_signature_api_plugin.cpp
    定义group_signature_api_plugin.hpp,中对应的函数
    ```
        #include <steem/plugins/group_signature_api/group_signature_api_plugin.hpp>
        #include <steem/plugins/group_signature_api/group_signature_api.hpp>

        namespace steem { namespace plugins { namespace group_signature {
            group_signature_api_plugin::group_signature_api_plugin() {}
            group_signature_api_plugin::~group_signature_api_plugin() {}

            void group_signature_api_plugin::set_program_options( options_description& cli, options_description& cfg) {}

            void group_signature_api_plugin::plugin_initialize( const variables_map& options)
            {
                api = std::make_shared< group_signature_api >();
            }

            void group_signature_api_plugin::plugin_startup() {}
            void group_signature_api_plugin:: plugin_shutdown() {}

        } } }
    ```
    6. group_signature_api.cpp
    定义group_signature_api_impl类，以及其中的各种函数
    ```
        #include <steem/plugins/group_signature_api/group_signature_api_plugin.hpp>
        #include <steem/plugins/group_signature_api/group_signature_api.hpp>

        namespace steem { namespace plugins { namespace group_signature {
            namespace detail
            {
                class group_signature_api_impl{
                    public:

                    const group_signature::group_signature_plugin& _gp; //定义指向group_signature_plugin的指针，从而可以调用该插件中定义的各种函数，完成密码学相关的操作

                    group_signature_api_impl(): _gp(appbase::app().get_plugin<steem::plugins::group_signature::group_signature_plugin>() )
                    {} //获取已经启动的group_siganture_plugin

                    ~group_signature_api_impl() {}
                    //参数必须写，可能是使用的函数定义不是用的 宏的问题？
                    get_vk_return get_vk(const get_vk_args &args)
                    {
                        get_vk_return a;
                        char temp1[400] = {'\0'};
                        element_snprintf(temp1,320,"%B", _gp.my->vk); //将element_t 类型变量转化为字符串
                        a.vk = temp1;
                        return a;
                    }
                    get_pk_return get_pk(const get_pk_args &args) const {
                        get_pk_return a;
                        char temp1[400] = {'\0'};
                        element_snprintf(temp1,320,"%B", _gp.my->mpk->h1);
                        a.pk = temp1;
                        return a;
                    }
                    get_ok_return get_ok(const get_ok_args &args)const {
                        get_ok_return b;
                        const char *e1 = args.e1.c_str();
                        const char *e2 = args.e2.c_str();
                        oktype ok(_gp.my->pairing);
                        _gp.my->openkey(e1,e2,&ok);
                        char temp1[400] = {'\0'};
                        element_snprintf(temp1,320,"%B", ok.ok1);
                        b.ok1 = temp1;
                        char temp2[400] = {'\0'};
                        element_snprintf(temp2,320,"%B", ok.ok2);
                        b.ok2 = temp2;
                        return b;
                    }
                    
                    extract_return extract(const extract_args &args)
                    {
                        extract_return key;
                        ZR_ELEMENT(UID,_gp.my->pairing);
                        int l = (int)strlen(args.userID.c_str());
                        printf("uerID length is %d\n", l);
                        printf("userID is %s\n",args.userID.c_str());
                        element_from_hash(UID,(char *)args.userID.c_str(),l);
                        usktype usk(_gp.my->pairing);
                        _gp.my->Extract_administrator(UID,&usk);
                        char temp1[400] = {'\0'};
                        element_snprintf(temp1,320,"%B", usk.b0);
                        key.b0 = temp1;
                        char temp2[400] = {'\0'};
                        element_snprintf(temp2,320,"%B", usk.b3);
                        key.b3 = temp2;
                        char temp3[400] ={'\0'};
                        element_snprintf(temp3,320,"%B", usk.b4);
                        key.b4 = temp3;
                        char temp4[400] ={'\0'};
                        element_snprintf(temp4,320,"%B", usk.b5);
                        key.b5 = temp4;
                        element_clear(UID);
                        return key;
                    }
                };
            }

            group_signature_api::group_signature_api()
            {
                auto gp_plugin = appbase::app().find_plugin<steem::plugins::group_signature::group_signature_plugin>();
                if(gp_plugin !=  nullptr){ //确保group_signature_plugin已经启动
                    my = std::make_unique<detail::group_signature_api_impl>();
                }
                else{
                    FC_ASSERT(false,"group_signature_plugin is not enabled");
                }
                JSON_RPC_REGISTER_API(STEEM_GROUP_SIGNATURE_API_PLUGIN_NAME);
            }

            group_signature_api::~group_signature_api() {}

            DEFINE_LOCKLESS_APIS( group_signature_api, (get_vk) (get_pk) (get_ok) (extract));
            
        }
        }
        }
    ```

