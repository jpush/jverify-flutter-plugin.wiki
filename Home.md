# 极光认证flutter 插件集成常见问题汇总
## 1、极光认证flutter插件API文档地址
  这个文档有详细的API使用说明https://github.com/jpush/jverify-flutter-plugin/blob/master/documents/APIs.md
## 2、如何改变授权页资源图片
   如果你要自定义授权的 UI 界面，以下设置的图片必须添加到资源文件里，具体参考API文档中的示例
  *  android项目将图片存放至drawable文件夹下，可使用图片选择器的文件名,例如：btn_login.xml,入参为"btn_login"。
 * ios项目存放在 Assets.xcassets。
