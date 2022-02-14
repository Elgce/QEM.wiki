# 关于engine3D.dll的使用

>作者：Elgce\
>时间：2022/2/14

* engine3D.dll用于将指定路径的obj或stl文件按照指定的比例进行模型简化，并将结果以stl文件的格式输出到指定路径
* 基于开源库：Meirshomron/MeshSimplification实现本dll文件
* engine3D.dll的实现原理为QEM算法

## engine3D使用方法
* 创建一个新的exe项目
* 在MeshSimplification文件夹中复制engine3D.lib engine3D.pdb engine3D.dll engine3D.exp
* 将上述文件放入新项目的Debug目录下
* engine3D中的includes,lib,libs文件夹添加到新项目的Debug中
* 将engine3D文件夹中的所有.h文件添加到新项目的头文件中
* 将engine3D.XXX，glew32XX.XXX,SDL2.XXX添加到新项目的资源文件中
* 项目属性->VC++目录->外部包含目录/库目录:添加includes，lib，libs三个文件夹
* 项目属性->C/C++->代码生成->运行库：多线程调试DLL(/MDd)
* 项目属性->链接器->附加依赖项：添加engine3D.lib

## engine3D调用
* 在文件开头#include"Shape.h"
* 通过#pragma comment(lib,"engine3D.lib")调用文件
* main函数前通过_declspec(dllimport) class Shape;调用dll中的Shape类
* 使用函数Shape(const std::string & fileName, int simplifyFlag, double percent, const char* outPath);实现接口功能
* fileName：读入文件的路径，应当以".obj"".stl"".STL"为文件后缀名
* simplifyFlag：0~不进行简化；1~进行简化
* percent:简化的比例，0~1的小数
* outPath：输出文件的保存路径
