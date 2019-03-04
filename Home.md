![Muses Art](https://s2.ax1x.com/2019/02/27/kTHTT1.png)
> Muses backend base on SSH integration.
# 开始

# API指南
- [Comment](https://github.com/MusesArt/MusesSpring/wiki/CommentController)【评论模块】
  - [findCommentByCommodityId](https://github.com/MusesArt/MusesSpring/wiki/CommentController#findCommentByCommodityId)【商品下的评论】
  - [addComment](https://github.com/MusesArt/MusesSpring/wiki/CommentController#addComment)【添加评论】
  - [deleteComment](https://github.com/MusesArt/MusesSpring/wiki/CommentController#deleteComment)【删除评论】
  - [findCommentByOrderCommodityID](https://github.com/MusesArt/MusesSpring/wiki/CommentController#findCommentByOrderCommodityId)【根据订单查看评论】
  - [addPraiseByCommentIdAndUserId](https://github.com/MusesArt/MusesSpring/wiki/CommentController#addPraiseByCommentIdAndUserId)【给评论点赞】
  - [deletePraiseByCommentIdAndUserId](https://github.com/MusesArt/MusesSpring/wiki/CommentController#deletePraiseByCommentIdAndUserId)【取消给评论点赞】
  - [getCommentInfoByCommodityId](https://github.com/MusesArt/MusesSpring/wiki/CommentController#getCommentInfoByCommodityId)【获取好评中评差评的数量】

- [Address](https://github.com/MusesArt/MusesSpring/wiki/AddressController)【地址模块】
  - [getDefaultAddress](https://github.com/MusesArt/MusesSpring/wiki/AddressController#getDefaultAddress)【获取默认收货地址】
- [Filter](https://github.com/MusesArt/MusesSpring/wiki/FilterController)【滤镜模块】
  - [findFilterList](https://github.com/MusesArt/MusesSpring/wiki/FilterController#findFilterList)【获取滤镜列表】
  - [addFilter](https://github.com/MusesArt/MusesSpring/wiki/FilterController#addFilter)【添加滤镜】
  - [deleteFilter](https://github.com/MusesArt/MusesSpring/wiki/FilterController#deleteFilter)【删除滤镜】
  - [updateFilter](https://github.com/MusesArt/MusesSpring/wiki/FilterController#updateFilter)【更新滤镜】
  - [findFilterById](https://github.com/MusesArt/MusesSpring/wiki/FilterController#findFIlterById)【查看某个滤镜】
  - [searchFilters](https://github.com/MusesArt/MusesSpring/wiki/FilterController#searchFilters)【搜索滤镜】
- [FilterCategory](https://github.com/MusesArt/MusesSpring/wiki/FilterCategoryController)【滤镜分类模块】
  - [getFilterCategoryList](https://github.com/MusesArt/MusesSpring/wiki/FilterCategoryController#getFilterCategoryList)【查看全部滤镜类别】
- [Python Flask](https://github.com/MusesArt/MusesSpring/wiki/PythonFlaskGPU)【滤镜GPU服务器】
  - [transfer](https://github.com/MusesArt/MusesSpring/wiki/PythonFlaskGPU#transfer)【风格迁移】
- [Python Django](https://github.com/MusesArt/MusesSpring/wiki/PythonDjangoGPU)【滤镜训练GPU服务器】