1、上传btrace 文件



2、编写跟踪脚本

/**
* user: caizhicun
* date: 2018/4/17
* time: 下午11:22
**/


import static com.sun.btrace.BTraceUtils.println;
import static com.sun.btrace.BTraceUtils.str;

import com.sun.btrace.AnyType;
import com.sun.btrace.BTraceUtils;
import com.sun.btrace.annotations.BTrace;
import com.sun.btrace.annotations.Kind;
import com.sun.btrace.annotations.Location;
import com.sun.btrace.annotations.OnMethod;
import com.sun.btrace.annotations.Return;
import com.sun.btrace.annotations.Self;

/**
* 打印方法入参及返回值
* <p>
* Created by caizhicun on 2018/4/17
*/
@BTrace(unsafe = true) // 表示这是一个BTrace跟踪脚本，并启用unsafe模式(因为使用了BTraceUtils以外的方法，即String.valueOf(obj))
public class MethodReturnTracing {

@OnMethod(clazz = "com.sankuai.meituan.deal.corebiz.service.DianPingLimitService", // 类的全限定名
method = "isLimitedByPartnerId", // 方法名
location = @Location(Kind.RETURN)) // 表示跟踪某个类的某个方法，位置为方法返回处
public static void onMethodReturn(@Self Object self, Integer partnerId, @Return AnyType result) { // @Return注解将上面被跟踪方法的返回值绑定到此探查方法>的参数上

println(BTraceUtils.Time.timestamp("yyyy-MM-dd HH:mm:ss")); // 打印时间

println("method self: " + str(self));

println("method params: " + partnerId); // 打印入参

println("method return: " + String.valueOf(result)); // 打印结果对象，因String.valueOf(obj)为外部方法，故需使用unsafe模式

println("=========================="); // 强烈建议加上，否则会因为输出缓冲看不到最新打印结果
}

}

3、查找进程id 21523

4、  执行脚本  btrace -u 21523 MethodReturnTracing.java