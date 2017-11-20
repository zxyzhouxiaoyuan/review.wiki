## 生产者消费者模式
```java
    //产品
    public class Product{
        private int id;
        public Product(int id){
            this.id = id;
        }
        public String toString(){
            return "产品" + this.id;
        }
    }
    //仓库
    public class Storage{
        BlockingQueue<Product> queues = new LinkedBlockingQueue<Product>(10);
        public void push(Product p) throws InterruptedException{
            queues.put(p);
        }
        public Product pop() throws InterruptedException{
            return queues.take();
        } 
    }
    //消费者
    public class Consumer implements Runnable{
        private String name;
        private Storage s = null;
        public Consumer(String name, Storage s){
            this.name = name;
            this.s = s;
        }
        public void run(){
            try{
                   while(true){
                       System.out.println(name + "准备消费产品。")
                       Product product = s.pop();
                       System.out.println(name + "已消费（" + product.toString() + ")。");
                       System.out.println("=================");
                       Thread.sleep(500);
                   }
               }catch(InterruptedException e){
                   e.printStackTrace();
               }
        }
    }
    //生产者
    public class Producer implements Runnable{
        private String name;
        private Storage s = null;
        public Producer(String name, Storage s){
            this.name = name;
            this.s = s;
        }
        public void run(){
            try{
                   while(true){
                       Product product = new Product((int)(Math.random() * 10000));  
                       System.out.println(name + "准备生产（" + product.toString() + ")。");
                       s.push(product);
                       System.out.println(name + "已消费（" + product.toString() + ")。");
                       System.out.println("=================");
                       Thread.sleep(500);
                   }
               }catch(InterruptedException e){
                   e.printStackTrace();
               }
        }
    }
    //主类
    public class ProducerConsumer {
        public static void main(String[] args) {
            ProducerConsumer pc = new ProducerConsumer();
            Storage s = pc.new Storage();
            ExecutorService service = Executors.newCachedThreadPool();
            Producer p = pc.new Producer("张三", s);
            Producer p2 = pc.new Producer("李四", s);
            Consumer c = pc.new Consumer("王五", s);
            Consumer c2 = pc.new Consumer("老刘", s);
            Consumer c3 = pc.new Consumer("老林", s);
            service.submit(p);
           //service.submit(p2);
           service.submit(c);
           service.submit(c2);
           service.submit(c3);
        
    }
```
BlockingQueue阻塞队列方法，在生成对象时指定容量大小
put()方法，容量达到最大时，自动阻塞
take()方法，容量为0时，自动阻塞