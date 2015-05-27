一，拿到一个图片url的时候，先判断图片的相对url是否以 /source/image/ 开头， 如果是则进入缓存读写逻辑， 不是就正常处理。

二，在 本地sd卡/应用内缓存 建立一个应用目录， 比如 /fitshike/ 。 然后把图片相对url和手机目录对应起来，获得一个图片的本机缓存地址。 例如： 
如果服务器返回一个图片url ：/source/image/course/coverSmall/jp55083cc32b9a3.jpeg
那么对应的本机缓存地址就应该是：  /fitshike/source/image/course/coverSmall/jp55083cc32b9a3.jpeg

三，拿着计算出来的图片缓存地址，看看有没有图片存在。没有就下载下来放到该地址，然后显示；有的话就直接读取显示。