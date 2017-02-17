> Introduction of RecyleBin and RecyclingPagerAdapter

### RecycleBin
根据ViewType保存暂时不出现在界面上的闲置的View，当高层模块需要View时通过getScrapView()获取，如果没有scrapView，则由高层模块自己创建，如果有，直接返回。
该类包含了多个容器：
`SparseArray<View>[] scrapViews`用一个SparseArray的数组保存闲置的View，ViewType就是数组的下标，每个SparseArray保存了同一个ViewType下的View。
`private View[] activeViews = new View[0];`保存了所有出现在界面上的活动View，目的是当数据源改变需要刷新所有的View时，可以将活动View保存在scrapViews中。
