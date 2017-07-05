# 安装
## 官方
官方安装网址参见 [Laravel Excel Installation](http://www.maatwebsite.nl/laravel-excel/docs/getting-started#installation)。
## 个人安装
简要步骤如下：  
1）composer require "maatwebsite/excel ~2.1.0";  
首先得安装有 `composer` ，具体的安装参见 [composer](http://docs.phpcomposer.com/00-intro.html)。  
2）在 Lumen 框架目录下执行 `mkdir config` 命令，创建 config 文件夹。  
3）在 Lumen 框架路径下 cp ./vender/maatwebsite/excel/src/config/excel.php ./config/ 命令。  
## 开启  
在 Lumen 框架的 bootstrap/app.php 中添加如下服务提供者：  
```C
/*
|--------------------------------------------------------------------------
| Register Service Providers
|--------------------------------------------------------------------------
|
| Here we will register all of the application's service providers which
| are used to bind services into the container. Service providers are
| totally optional, so you are not required to uncomment this line.
|
*/

// $app->register(App\Providers\AppServiceProvider::class);
// $app->register(App\Providers\AuthServiceProvider::class);
// $app->register(App\Providers\EventServiceProvider::class);
 $app->register(Maatwebsite\Excel\ExcelServiceProvider::class);

```