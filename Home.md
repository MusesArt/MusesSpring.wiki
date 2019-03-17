![Muses Art](https://s2.ax1x.com/2019/02/27/kTHTT1.png)

> Muses backend base on SSH integration.

# 开始

# API指南

- Banner【轮播模块】
  - listBanner【列出所有轮播图】
- [Commodity](https://github.com/MusesArt/MusesSpring/wiki/CommodityController)【商品模块】
  - [getCommoditiesPage](https://github.com/MusesArt/MusesSpring/wiki/CommodityController#getCommoditiesPage)【搜索商品】
  - [getCommodity](https://github.com/MusesArt/MusesSpring/wiki/CommodityController#getCommodity)【商品详情信息】
  - [deleteCommodity](https://github.com/MusesArt/MusesSpring/wiki/CommodityController#deleteCommodity)【删除商品】
  - [addCommodity](https://github.com/MusesArt/MusesSpring/wiki/CommodityController#addCommodity)【添加商品-用于创作页结算】
- Favorite【收藏模块】
  - addFavCommodity【添加商品至收藏】
  - deleteFavCommodity【移除收藏】
  - listFavCommodity【列出所有收藏商品】
  - deleteAllFavCommodity【清空收藏夹】
  - countFavCommodity【统计收藏夹商品数量】
- [Comment](https://github.com/MusesArt/MusesSpring/wiki/CommentController)【评论模块】
  - [findCommentByCommodityId](https://github.com/MusesArt/MusesSpring/wiki/CommentController#findCommentByCommodityId)【商品下的评论】
  - [addComment](https://github.com/MusesArt/MusesSpring/wiki/CommentController#addComment)【添加评论】
  - [deleteComment](https://github.com/MusesArt/MusesSpring/wiki/CommentController#deleteComment)【删除评论】
  - [findCommentByOrderCommodityID](https://github.com/MusesArt/MusesSpring/wiki/CommentController#findCommentByOrderCommodityId)【根据订单查看评论】
  - [addPraiseByCommentIdAndUserId](https://github.com/MusesArt/MusesSpring/wiki/CommentController#addPraiseByCommentIdAndUserId)【给评论点赞】
  - [deletePraiseByCommentIdAndUserId](https://github.com/MusesArt/MusesSpring/wiki/CommentController#deletePraiseByCommentIdAndUserId)【取消给评论点赞】
  - [getCommentInfoByCommodityId](https://github.com/MusesArt/MusesSpring/wiki/CommentController#getCommentInfoByCommodityId)【获取好评中评差评的数量】
- Cart【购物车模块】
  - listCart【列出所有购物车商品】
  - getCart【获取某一项购物车数据】
  - updateCart【更新购物车数据】
  - deleteFromCart【删除购物车记录】
  - addToCart【添加商品至购物车】
- [Address](https://github.com/MusesArt/MusesSpring/wiki/AddressController)【地址模块】
  - getAllAddress【获取所有地址】
  - deleteAddress【清空所有地址】
  - addAddress【添加收货地址】
  - modifyAddress【编辑收货地址】
  - getAddressItem【获取某一条收货地址】
  - deleteAddressItem【删除某一条收货地址】
  - [getDefaultAddress](https://github.com/MusesArt/MusesSpring/wiki/AddressController#getDefaultAddress)【获取默认收货地址】
- [Order](https://github.com/MusesArt/MusesSpring/wiki/OrderController)【订单模块】
  - [listOrder](https://github.com/MusesArt/MusesSpring/wiki/OrderController#listOrder)【获取订单列表，包括代付款、待发货、待收货、待评价】
  - [updateOrder](https://github.com/MusesArt/MusesSpring/wiki/OrderController#updateOrder)【更新订单状态（未付款->已付款）】
  - [deleteOrder](https://github.com/MusesArt/MusesSpring/wiki/OrderController#deleteOrder)【删除订单】
  - [addOrder](https://github.com/MusesArt/MusesSpring/wiki/OrderController#addOrder)【从购物车中添加订单】
  - [addOrderDirectly](https://github.com/MusesArt/MusesSpring/wiki/OrderController#addOrderDirectly)【直接从商品详情页下单】

- [Filter](https://github.com/MusesArt/MusesSpring/wiki/FilterController)【滤镜模块】
  - [findFilterList](https://github.com/MusesArt/MusesSpring/wiki/FilterController#findFilterList)【获取滤镜列表-已训练】
  - [addFilter](https://github.com/MusesArt/MusesSpring/wiki/FilterController#addFilter)【添加滤镜-给服务器使用的】
  - [deleteFilter](https://github.com/MusesArt/MusesSpring/wiki/FilterController#deleteFilter)【删除滤镜】
  - [updateFilter](https://github.com/MusesArt/MusesSpring/wiki/FilterController#updateFilter)【更新滤镜】
  - [findFilterById](https://github.com/MusesArt/MusesSpring/wiki/FilterController#findFIlterById)【查看某个滤镜】
  - [searchFilters](https://github.com/MusesArt/MusesSpring/wiki/FilterController#searchFilters)【搜索滤镜】
  - [useFilter](https://github.com/MusesArt/MusesSpring/wiki/FilterController#useFilter)【统计滤镜使用次数】
- [FilterCategory](https://github.com/MusesArt/MusesSpring/wiki/FilterCategoryController)【滤镜分类模块】
  - [getFilterCategoryList](https://github.com/MusesArt/MusesSpring/wiki/FilterCategoryController#getFilterCategoryList)【查看全部滤镜类别】
- User【用户模块】
  - loginByUsername【用户名登录】
  - loginByMobile【手机号登录】
  - registerByMobile【手机号注册】
  - changePassword【修改密码】
  - deleteByUserId【注销账户】
  - getUserInfoByToken【获取用户信息】
  - updateUserInfoByToken【更新用户信息】
- [Python Flask](https://github.com/MusesArt/MusesSpring/wiki/PythonFlaskGPU)【滤镜GPU服务器】
  - [transfer](https://github.com/MusesArt/MusesSpring/wiki/PythonFlaskGPU#transfer)【风格迁移】
- [Python Django](https://github.com/MusesArt/MusesSpring/wiki/PythonDjangoGPU)【滤镜训练GPU服务器】
  - [create_filter](https://github.com/MusesArt/MusesSpring/wiki/PythonDjangoGPU#create_filter)【新增训练滤镜】
  - [filter_list](https://github.com/MusesArt/MusesSpring/wiki/PythonDjangoGPU#filter_list)【查询某用户未训练完成滤镜】