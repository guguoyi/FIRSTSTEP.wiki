Java 设计模式总结：
  适配器模式: 1. 类的适配器. 2.实例的适配器. 3.接口的适配器
  适配器模式使用场景：
  用来解决新旧接口的兼容性问题 给出一个例子：
 [例1]( http://cache.baiducontent.com/c?m=9f65cb4a8c8507ed4fece7631046893b4c4380146d96864968d4e414c42246091d35bfee7f770703a795223a54b21a1cacab672c601e76e0dd9bd3149ca691222a8d2c30721992044f934fa0dc3756d651e34d98a80e90bce733e3b9a3d7c82056dd52756df1f69c290103bb1ce76447f4a7e95f635e07c9e92713fe4e0628882230a137f8f7416d10f181ca2c4e&p=8c759a46d6c718b11abe9b7c545f81&newp=8a49c75d908412a05abd9b7d0d1293231610db2151d4d1116b82c825d7331b001c3bbfb423241600d6c27a610aab425aecf23573360021a3dda5c91d9fb4c57479&user=baidu&fm=sc&query=%CA%CA%C5%E4%C6%F7%C4%A3%CA%BD%D3%A6%D3%C3%B3%A1%BE%B0&qid=e4e3091300031b2f&p1=3)
  下面介绍三种适配器的实现：
1. 实例的适配器.
`class Origin {`
    `public void method1() {`
        `System.out.println("this is the original method");`
    `}`
`}`
`interface Targetable {`
    `void method1();`
    `void method2();`
`}`

`class Wrapper implements Targetable {`

    `private Origin origin;`
    `public Wrapper(Origin origin) {`
        `this.origin = origin;`
    `}`
    `@Override`
    `public void method1() {`
        `origin.method1();`
    `}`

    `@Override`
    `public void method2() {`
        `System.out.println("this is the targetable method");`
    `}`
`}`

`public class ISP {`
    `public static void main(String [] args) {`
        `Wrapper wrapper = new Wrapper(new Origin());`
        `wrapper.method1();`
        `wrapper.method2();`
    `}`
`}`
2.类的适配器.
`class Source {`
    `public void method1() {`
        `System.out.println("this is original method");`
    `}`
`}`
`interface Target {`
    `void method1();`
    `void method2();`
`}`

`class Adapter extends Source implements Target {`
    `@Override`
    `public void method2() {`
        `System.out.println("this is the target method");`
    `}`
`}`
`public class CSP {`
    `public static void main(String [] args) {`
        `Target tar = new Adapter();`
        `tar.method1();`
        `tar.method2();`
    `}`
`}`
3.接口的适配器
`interface SourceTarget {`
    `void method1();`
    `void methdo2();`
`}`

`abstract class Wrapper1 implements SourceTarget {`
    `@Override`
    `public void method1() {`
        `System.out.println("From wrapper method1");`
    `}`

    `@Override`
    `public void methdo2() {`
        `System.out.println("From wrapper method2");`
    `}`
`}`

`class SubSource1 extends Wrapper1 {`
    `@Override`
    `public void method1() {`
       `System.out.println("From SubSource1 method1");`
    `}`
`}`

`class SubSource2 extends Wrapper1 {`
    `@Override`
    `public void methdo2() {`
        `System.out.println("From SubSource2 method2");`
    `}`
`}`

`public class ITFSP {`
    `public static void main(String [] args) {`
        `SourceTarget st1 = new SubSource1();`
        `SourceTarget st2 = new SubSource2();`
        `st1.method1();`
        `st1.methdo2();`

        `st2.method1();`
        `st2.methdo2();`
    `}`
`}`