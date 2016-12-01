JAVA.NIO: Non-blocking 

同步与异步，多线程是解决异步的一个手段；

阻塞与非阻塞，阻塞和非阻塞的区别关键在于当发出请求一个操作时，如果条件不满足，是会一直等待还是返回一个标志信息。

多路复用IO模型是目前使用得比较多的模型。Java NIO实际上就是多路复用IO。

http://www.cnblogs.com/dolphin0520/p/3916526.html

NIO的基础概念：
Channel(FileChannel, SocketChannel, ServerSocketChannel, DatagramChannel), Buffer(ByteBuffer, IntBuffer, CharBuffer, LongBuffer,DoubleBuffer, ShortBuffer), Selector(Selector类是NIO的核心类，Selector能够检测多个注册的通道上是否有事件发生，如果有事件发生，便获取事件然后针对每个事件进行相应的响应处理。)

http://www.cnblogs.com/dolphin0520/p/3919162.html