### 增加paper_object 和 paper_content_object
一篇paper通过两个object进行存储，paper_object记录paper的作者，签名等信息，paper_conent_object记录paper的title，body，paper_id信息。
1. 增加paper_object的声明
   在`libraries/chain/include/steem/chain/steem_object_types.hpp`中增加paper_object的定义：
   ```
        typedef oid< paper_object                           > paper_id_type;
        typedef oid< paper_content_object                   > paper_content_id_type;
    ```
2. 添加paper_object,paper_conent_object的具体定义，及其索引方式
   在`libraries/chain/include/steem/chain`下新建文件`paper_object_hpp`,在其中编写如下代码：
   ```
        #pragma once
        #include <steem/chain/steem_fwd.hpp>

        #include <steem/protocol/authority.hpp>
        #include <steem/protocol/steem_operations.hpp>

        #include <steem/chain/steem_object_types.hpp>
        #include <steem/chain/witness_objects.hpp>

        namespace steem { namespace chain {
            using steem::protocol::signature_data;
            class paper_object : public object < paper_object_type, paper_object >
            {
                STEEM_STD_ALLOCATOR_CONSTRUCTOR( paper_object )

                public:
                    template< typename Constructor, typename Allocator >
                    paper_object( Constructor&& c, allocator< Allocator> a )
                        :permlink( a )
                    {
                        c( *this );
                    }

                    id_type           id;
                    
                    string            author;
                    account_name_type account;

                    signature_data    signature;
                    shared_string     permlink;
                    time_point_sec last_update;
                    time_point_sec    created;
            };

            class paper_content_object : public object< paper_content_object_type, paper_content_object >
            {
                STEEM_STD_ALLOCATOR_CONSTRUCTOR( paper_content_object )

                public:
                    template< typename Constructor, typename Allocator >
                    paper_content_object( Constructor&& c, allocator< Allocator > a ) :
                        title( a ), body( a )
                    {
                        c( *this);
                    }

                    id_type           id;
                    
                    paper_id_type     paper;

                    shared_string     title;
                    shared_string     body;
            };

            struct by_permlink;
            struct by_last_update;
            // object采用多维容器存储，可以定义多种索引
            typedef multi_index_container<
                paper_object,
                indexed_by<
                    ordered_unique< tag< by_id >, member< paper_object, paper_id_type, &paper_object::id> >, //按论文id索引
                    ordered_unique< tag< by_permlink >, // 按论文的permlink索引，使用account和permlink的组合进行索引
                        composite_key< paper_object,
                            member< paper_object, string, &paper_object::author >,
                            member< paper_object, shared_string, &paper_object::permlink >
                        >,
                        composite_key_compare< std::less< account_name_type >, strcmp_less >
                        >
                >,
                allocator< paper_object >
            > paper_index;

            struct by_paper;

            typedef multi_index_container<
                paper_content_object,
                indexed_by<
                    ordered_unique< tag< by_id >, member< paper_content_object, paper_content_id_type, &paper_content_object::id > >,
                    ordered_unique< tag< by_paper >, member< paper_content_object, paper_id_type, &paper_content_object::paper > >
                >,
                allocator< paper_content_object >
            > paper_content_index;

        } } 

        FC_REFLECT( steem::chain::paper_object,
                    (id)(author)(account)(signature)(permlink)
                    (last_update)(created)
                )

        CHAINBASE_SET_INDEX_TYPE( steem::chain::paper_object, steem::chain::paper_index )

        FC_REFLECT( steem::chain::paper_content_object,
                    (id)(paper)(title)(body) )

        CHAINBASE_SET_INDEX_TYPE( steem::chain::paper_content_object, steem::chain::paper_content_index )
        //help函数的意义，不知道，只是仿照其他object类型添加上了
        namespace helpers
        {
            using steem::chain::shared_string;

            template <>
            class index_statistic_provider<steem::chain::paper_index>
            {
            public:
                typedef steem::chain::paper_index IndexType;
                
                index_statistic_info gather_statistics(const IndexType& index, bool onlyStaticInfo) const
                {
                    index_statistic_info info;
                    gather_index_static_data(index, &info);

                    if(onlyStaticInfo == false)
                    {
                        for(const auto& o : index)
                        {
                            info._item_additional_allocation += o.permlink.capacity()*sizeof(shared_string::value_type);
                        }
                    }

                    return info;
                }
            };

            template <>
            class index_statistic_provider<steem::chain::paper_content_index>
            {
            public:
                typedef steem::chain::paper_content_index IndexType;

                index_statistic_info gather_statistics(const IndexType& index, bool onlyStaticInfo) const
                {
                    index_statistic_info info;
                    gather_index_static_data(index, &info);

                    if(onlyStaticInfo == false)
                    {
                        for(const auto& o : index)
                        {
                            info._item_additional_allocation += o.title.capacity()*sizeof(shared_string::value_type);
                            info._item_additional_allocation += o.body.capacity()*sizeof(shared_string::value_type);
                        }
                    }

                    return info;
                }
            };
        }
3. 添加在数据库中查找paper_object的函数
   在`libraries/chain/databse.cpp`文件中增加查找和获取paper_object的函数：
   ```
        const paper_object& database::get_paper(const string& author, const shared_string& permlink ) const
        {
            try{
                return get<paper_object, by_permlink>(boost::make_tuple(author, permlink));
            }FC_CAPTURE_AND_RETHROW( (author)(permlink) ) 
        }

        const paper_object* database::find_paper(const string& author, const shared_string& permlink) const
        {
            return find<paper_object, by_permlink>(boost::make_tuple(author, permlink));
        }
    ```
    这两个函数需要在对应的database.hpp中进行声明
4. paper_object增加完成后，对于要使用paper_object的代码中要include paper_object.hpp
   
### 增加operation
在本系统中一共增加了两个operation：commit_paper和apply_open，下面以commit_paper为例，说明增加Operaion的方法
1. steem中区块与交易的组织形式
   steem中区块的结构与以太坊相似，有头部，以及主体中的merkle根和交易组成
   ```
    struct block_header
    {
        digest_type                   digest()const;
        block_id_type                 previous;
        uint32_t                      block_num()const { return num_from_id(previous) + 1; }
        fc::time_point_sec            timestamp;
        string                        witness;
        checksum_type                 transaction_merkle_root;
        block_header_extensions_type  extensions;

        static uint32_t num_from_id(const block_id_type& id);
    };

    struct signed_block_header : public block_header
    {
        block_id_type              id()const;
        fc::ecc::public_key        signee( fc::ecc::canonical_signature_type canon_type = fc::ecc::bip_0062 )const;
        void                       sign( const fc::ecc::private_key& signer, fc::ecc::canonical_signature_type canon_type = fc::ecc::bip_0062 );
        bool                       validate_signee( const fc::ecc::public_key& expected_signee, fc::ecc::canonical_signature_type canon_type = fc::ecc::bip_0062 )const;

        signature_type             witness_signature;
    };
    struct signed_block : public signed_block_header
    {
        checksum_type calculate_merkle_root()const;
        vector<signed_transaction> transactions;
    };
    ```
    steem中的交易与以太坊中交易有较大的差别，主要包括一下四个成员变量
    ```
        uint16_t ref_block_num = 0; //本交易产生时已经产生区块的个数，即本交易最早可能被打包到这个区块之后的一个块中
        uint32_t ref_block_prefix = 0; //本交易最晚被打包的区块，其值的确定，可参考steem-python库

        fc::time_point_sec expiration; // 交易有效期

        vector<operation> operations; //交易中包含的operation,每个operation表示一种要对区块进行相应的操作
        extensions_type extensions; // 可能存在的额外数据
    ```
    因此，当我们需要对区块或者数据库进行一种新的操作，必须在steem中增加一种新的operaion。
2. 定义commit_paper operation
   1. 创建 struct commit_paper_operation
   
   在`libraries/protocol/include/steem/procotol/steem_operations.hpp`中增加如下结构体
   ```
        struct commit_paper_operation : public base_operation
    {
        // commit_paper operaion需要传入的数据
        account_name_type account; 
        string            author;
        string            permlink;

        string            title;
        string            body;
        string            json_metadata;

        string            c0;
        string            c5;
        string            c6;
        string            e1;
        string            e2;
        string            e3;
        string            c;
        string            s1;
        string            s2;
        string            s3;
        // 合法性检查函数，每个Operaion固定拥有
        void validate()const;
        //这个operation需要的权限， 下面表示，这个账户必须有posting的权限，才能完成这个Operaion
        void get_required_posting_authorities( flat_set<account_name_type>& a )const{ a.insert(account); }
    };
    ```
   在该文件的最后，需仿照其他operaion，增加一个关于这个operaion的反射
    ```
        FC_REFLECT( steem::protocol::commit_paper_operation, (account)(author)(permlink)(title)(body)(json_metadata)(c0)(c5)(c6)(e1)(e2)(e3)(c)(s1)(s2)(s3))
    ```
   1. 在`libraries/protocol/include/steem/procotol/operations.hpp`增加`commit_paper_operation`,该文当中定义的operation的顺序不能轻易改变，某个operaion的位置是operation的id，在交易的序列化，验证签名中都需要用到，而且这里的顺序，必须与steem-python中的operaion的顺序相同
   2. 增加该operation执行时的相关信息
   在`librairies/plugins/include/steem/plugins/rc/resource/resource_sizes.hpp`中的`struct operation_exec_info`增加 `commit_paper_operation_exec_time = 897000`,时间可以自己设置，在文件底部同样增加上`commit_paper_operation_exec_time`的反射。在libraries/plugins/rc/resource_count.cpp中的`struct count_operaion_visitor`中增加如下代码：
   ```
        void operator()( const commit_paper_operation& op )const
        {
                    state_bytes_count +=
                        _w.paper_object_base_size
                    + _w.paper_object_permlink_char_size * op.permlink.size();

                    execution_time_count += _e.commit_paper_operation_exec_time;
        }
   ```
   其中的`paper_object_base_size`是之后要增加的`paper object`的大小信息，在`librairies/plugins/include/steem/plugins/rc/resource/resource_size.hpp`中的`state_object_size_info`设置
   1. 在文件`libraries/chain/util/impacted.cpp`中的`struct get_impacted_account_visitor`增加如下代码：
   ```
        void operator()( const commit_paper_operation& op )
        {
            _impacted.insert( op.account );
        }
   ```
   增加这段代码的原因尚不明确
    1. 定义operation合法检查函数
   在`libraris/protocol/steem_operations.cpp`中，增加合法性检查函数，该函数对应于`steem_operation.hpp`中声明的`vliadate`函数
   ```
        void commit_paper_operation::validate() const{
            validate_account_name( account ); //是否是合法账户
            
            //参数检查，还可以添加其他的检查策略
            FC_ASSERT( title.size() < STEEM_COMMENT_TITLE_LIMIT,
                "Title size limit exceeded. Max: ${max} Current: ${n}", ("max", STEEM_COMMENT_TITLE_LIMIT - 1)("n", title.size()) );
            FC_ASSERT( fc::is_utf8( title ), "Title not formatted in UTF8" );
            FC_ASSERT( body.size() > 0, "Body is empty" );
            FC_ASSERT( fc::is_utf8( body ), "Body not formatted in UTF8" );
            validate_permlink( permlink );
        }    
   ```
   1. 定义do_apply函数。
   一个operation的真正要进行的操作是在operation对应的`evaluator`中的do_apply函数定义的。
   首先在`libraries/chain/include/steem/chain/steem_evaluator.hpp`中添加`commit_paper`的定义：
   `STEEM_DEFINE_EVALUATOR( commit_paper )`，每个evaluator都要在`libraries/chain/database.cpp`中进行注册
   `_my->_evaluator_registry.register_evaluator< commit_paper_evaluator                   >();`。
   然后在`libraries/chain/evaluator.cpp`中编写do_apply函数：
   ```
        void commit_paper_evaluator::do_apply( const commit_paper_operation& o ){
   
        const steem::plugins::group_signature::group_signature_plugin& _gpp =  appbase::app().get_plugin<steem::plugins::group_signature::group_signature_plugin>(); // 获取group_signature_plugin
        steem::plugins::group_signature::signaturetype sig(_gpp.my->pairing); //将签名由字符串转化为element_t 类型
        element_set_str(sig.c0, o.c0.c_str(), 10);
        element_set_str(sig.c5, o.c5.c_str(), 10);
        element_set_str(sig.c6, o.c6.c_str(), 10);
        element_set_str(sig.e1,o.e1.c_str(), 10);
        element_set_str(sig.e2, o.e2.c_str(), 10);
        element_set_str(sig.e3, o.e3.c_str(), 10);
        element_set_str(sig.p->c, o.c.c_str(), 10);
        element_set_str(sig.p->s1, o.s1.c_str(), 10);
        element_set_str(sig.p->s2, o.s2.c_str(), 10);
        element_set_str(sig.p->s3, o.s3.c_str(), 10);
        element_t m;
        element_init_Zr(m, _gpp.my->pairing);
        element_from_hash(m,(void *)o.title.c_str(),(int)o.title.length());

        FC_ASSERT(_gpp.my->Verify(m,&sig), "Group signature is invalid");//验证签名合法性

        FC_ASSERT( o.title.size() + o.body.size(), "Cannot update comment because nothing appears to be changing." );
        //使用by_permlink方法索引,需提供author 和permlink
        const auto& by_permlink_idx = _db.get_index< paper_index >().indices().get< by_permlink >();
        auto itr = by_permlink_idx.find( boost::make_tuple( o.author, o.permlink ) );// 查找论文
        auto now = _db.head_block_time();
        if ( itr == by_permlink_idx.end() )
        {
            const auto& new_paper = _db.create< paper_object >( [&]( paper_object& pap )//创建新的paper_object
            {
                pap.created = now;
                pap.account = o.account;
                pap.author = o.author;
                from_string( pap.permlink, o.permlink );
                //写入签名
                element_to_bytes(pap.signature.c0.begin(), sig.c0);
                element_to_bytes(pap.signature.c5.begin(), sig.c5);      
                element_to_bytes(pap.signature.c6.begin(), sig.c6);      
                element_to_bytes(pap.signature.e1.begin(), sig.e1);
                element_to_bytes(pap.signature.e2.begin(), sig.e2);
                element_to_bytes(pap.signature.e3.begin(), sig.e3);      
                element_to_bytes(pap.signature.c.begin(), sig.p->c);
                element_to_bytes(pap.signature.s1.begin(), sig.p->s1);
                element_to_bytes(pap.signature.s2.begin(), sig.p->s2);
                element_to_bytes(pap.signature.s3.begin(), sig.p->s3);      
            });

            _db.create< paper_content_object >( [&]( paper_content_object& con )//论文内容使用paper_content存储
            {
                con.paper = new_paper.id;
                from_string( con.title, o.title );
                from_string( con.body, o.body );
            });

        }
        else{
            FC_ASSERT(false, "This paper is already exist");
        }

        }
    ```
