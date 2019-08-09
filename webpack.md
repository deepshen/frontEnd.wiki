# webpack中filename和chunkfilename的区别
### filename是制定输出文件的名字；chunkfilename是内部引入，entry没有制定的文件打包后的文件名称。
# webpack中hash和chunkhash,contenthash的却别
### 简单的说hash 计算与整个项目的构建相关；chunkhash 计算与同一 chunk 内容相关；contenthash 计算与文件内容本身相关。
### 详细的说就是hash是统一的，一个改变，由于hash是统一的缓存，全部打包跟着换。
### chunkhash 就是entry入口文件的hash值一致，但是内部引用的文件发生了改变，而不想重新打包没有改变的文件。
### contenthash就是各个文件区分开。