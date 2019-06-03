* rds可用于集成项目中公用组件、mixin、directive、filter以及公用方法。
* rds开发完成后会以npm包的形式发布
* rds需要提供install方法，用于在应用中使用的时候提供注册功能。
* rda在引用rds时需要通过在rda.config.js中配置suites选项的形式，添加rds的包名以达到引用的效果。
* 配置的suites选项，rdc会在合适的时机生成相应的引用代码到rdc的main.js中，项目中不需要额外的配置