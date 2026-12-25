ENG: (For reading javadoc, you can use Google Translate. becouse I not translated this file)

About the project:
This is a lightweight interpreted programming language with an interpreter in a jar size of less than 50 KB. XS can serve as a scripting language in a project or as a standalone language. XS can interact with the Java ecosystem and make system calls, and also features built-in multithreading and the ability to make system calls.

Regarding security: when using XS.jar as a library, you can set the `cando=false` flag; this prevents the program from making system calls, alters multithreading behavior, and disables potentially dangerous functions. Note: input and output functions may not work in secure mode.

This contains an interpreter for the XS programming language and its Javadoc. Details are in Javadoc. The XS documentation is in engxsdoc.txt.

XS project: https://github.com/iv-g-ru/XScmd

Usage:

To run an XS program without creating a custom Java application that uses XS: `java -jar "path/to/XS.jar" path_to_XS_code XS_program_arguments ...`

To run via a component: add `XS.jar` to your classpath and call `org.iv_g.main.MainXS.main(new String[]{path_to_XS_code, XS_program_arguments, ...})` in your project, or consult the Javadoc for other launch methods.

Syntax for Notepad++: xs.xml (in Notepad++, Syntax > Custom Syntax > Set Custom Syntax > Import)

The compact size of the JAR will also ensure faster startup and JIT compilation. Current size: 44,1 KB (45 212 bytes)

XS programs in silent mode can do anything the operating system command line or any Java program can.

More details about the language's capabilities are available in xsdoc.txt

Instructions for using javafoc.rar: 1- unzip the archive, 2- open the index.html file, 3- congratulations, you've opened Javadoc.

EXAMPLE:
<pre>
var[a]
var[b]
set[a|10]
set[b|20]
+[result|a|b]
pr[result]
</pre>

<pre>
::cm sum
var[result]
+[result|arg0|arg1]
pr[result]
::end
sum[1|6]
</pre>

<pre>
arr[arr|5]
arrset[arr|0|42]
arrget[arr|0|value]
pr[value]
</pre>

</pre>


RU:

О проекте:
Это лёгкий интерпретируемый язык программирования с интерпретатором меньше 50 кб jar . XS может служить как скриптовый язык в проекте, так и как самостоятельным языком. XS может взаимодейсвовать с экосистемой java и выполнять системные вызовы, а так же имеет всторенную многопоточность и имеет возможность выполнять системные вызовы.

о безопасности: при использовании XS.jar в качестве библиотеки вы можете установить фалг cando=false , тогда программе не будут доступны системные вызовы, изменена многопоточность, в так же не будут работать любые опасные функции, важно: в безопасном режиме функции ввода и вывода могут не работать

тут содержится интерпретатор для языка программирования XS и javadoc к нему. подробности в javadoc. документация по языку XS в xsdoc.txt.

проект на языке xs: https://github.com/iv-g-ru/XScmd

Использование:

 запуск программы на XS без создания собственной программы на java используйщей XS: java -jar "путь к фалйу XS.jar" путь_к_XS_коду аргументы_программе_XS аргументы_программе_XS ... 
 
  запуск через библиотеку : установить classpath к файлу XS.jar , в проекте написать org.iv_g.main.MainXS.main(new String[]{путь_к_XS_коду, аргументы_программе_XS, аргументы_программе_XS, ... } или посмотреть способы запуска из javadoc

синтаксис для notepad++ : xs.xml (в notepad++ синтаксисы > польз. синтаксис > задать свой синтаксис > импорт)

компактность jar так же обеспечит более высокую скорость запуска, и jit компиляции. вес на текущий момент: 44,1 КБ (45 212 байт)

программы на XS в громком режиме способны выполнять всё что способна выполнять командная строка операционной системы или любая java программа

более подробно о возможностях языка написано в xsdoc.txt 

инструкция по использованию javadoc.rar : 1- распакуйте архив, 2- откройте файл index.html, 3- поздравляю, вы открыли javadoc 

ПРИМЕР:
 <pre>
   var[a]
   var[b]
   set[a|10]
   set[b|20]
   +[result|a|b]
   pr[result]
 </pre>

 <pre>
   ::cm sum
       var[result]
       +[result|arg0|arg1]
       pr[result]
   ::end
   sum[1|6]
 </pre>
 
 <pre>
   arr[arr|5]
   arrset[arr|0|42]
   arrget[arr|0|value]
   pr[value]
 </pre>
 
 </pre>
 
нахрена я это делаю...
XS-это на самом деле ХS(Х-кирилическая), это Хрень Slow, ведь XS всё таки интерпритатор, от того S как Slow, медленный, а Хрень потому что за 7 часов шо-то иное как хрень (тем более мне) не сделать, однако XS уже не хрень, от того первого XS почти ничего уж не осталось