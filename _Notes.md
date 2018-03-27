拿到链接，用urllib2打开后获取到整个页面，用lmxl解析获取到的整个页面。
遍历在这个页面想要拿到的数据的标签
urllib2.urlopen（urllib2.Request（链接））
BeautifulSoup（整个页面，‘lxml‘）
find_all 全部（’标签‘，’标识‘）  标识例如class
