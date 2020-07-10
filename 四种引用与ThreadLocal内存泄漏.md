java里有四种引用,强引用，软引用，弱引用，虚引用

# 强引用
``` java
package test

public class M {
    protected void finalize() throws Throwable {
        System.out.println("finalize");
    }
}

package test
import java.io.IOException;

public class NormalReferenceTest {
    public static void main(String args[]) {
        M m = new M();
        m = null;
        System.gc();// DisableExplicitGC
        System.out.println(m);

        System.in.read(); // 阻塞main线程，给垃圾回收线程时间执行
    }
}

```
当没有引用指向m对象时，gc会触发finalize方法

# 软引用
当内存不够的时候，gc会将其回收。常用于缓存
``` java
package test
import java.io.IOException;
import java.lang.ref.SoftReference;

public class SoftReferenceTest {
    public static void main(String args[]) { // Xmx=20M
        SoftReference<byte[]> m = new SoftReference<>(new byte[1024 * 1024 * 10]); // 10M
        System.out.println(m.get());
        System.gc();// DisableExplicitGC
        try {
            Thread.sleep(500);
        } catch(InterrunptedException e) {
            // nothing
        }
        System.out.println(m.get()); // can get instance
        byte[] b = new byte[1024 * 1024 * 15]; // 15M
        System.out.println(m.get()); // null,这里15M+10M超过20M最大内存，导致gc发现软引用就直接清了。
    }
}
```

# 弱引用
一触发gc就直接释放弱引用
``` java
package test;
import java.lang.ref.WeakReference;

public class WeakReferenceTest {
    public static void main(String args[]) {
        WeakReference<M> m = new WeakReference<>(new M());
        System.out.println(m.get());
        System.gc();// DisableExplicitGC
        System.out.println(m.get()); // null
    }
}
```

# 虚引用
ref.get()方法永远返回null，仅仅是用来触发jvm释放。如果jvm gc了虚引用的对象。jvm会把对象放入ReferenceQueue。垃圾回收线程可以不停的poll，如果取到则代表jvm gc了虚引用所指向的对象。

在释放直接内存的时候经常被用到。所以对于没有虚拟机，零拷贝的语言，不会有虚引用

``` java
package test;
import java.lang.ref.WeekReference;

public class PhantomReferenceTest {
    private static final List<Object> LIST = new LinkedList<>();
    private static final ReferenceQueue<M> QUEUE = new ReferenceQueue<>();

    public static void main(String args[]) {// Xmx 10M
        PhantomReference<M> phantomRef = new PhantomReference<>(new M(), QUEUE);
        System.out.println(phantomRef.get()); // null
        new Thread(() -> {
            while(true) {
                LIST.add(new byte[1024 * 1024]);
                try {
                    Thread.sleep(1000);
                } catch(InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
                System.out.println(phantomRef.get());// null
            }
        }).start();

        new Thread(() -> {
            while (true) {
                Reference<? extends M> poll = QUEUE.poll();
                if (poll != null) {
                    System.out.println("虚引用被Jvm回收了");
                }
            }
        }).start();

        try {
            Thread.sleep(500);
        } catch(Exception e) {

        }
    }
}
```

# ThreadLocal
``` java
```
