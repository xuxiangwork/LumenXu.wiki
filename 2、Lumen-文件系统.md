## 简介
Lumen 不像 Laravel 自身就基于 [Flysystem](https://github.com/thephpleague/flysystem) 提供文件抽象系统。在 Lumen 中希望像 Laravel 一样使用文件系统，需要自己将 Flysysem 库集成到 Lumen 中。 
## 安装  
简要的安装步骤如下：  
1）composer require league/flysystem  
和 excel 模块安装的过程类似，需要安装有 `composer`，具体的安装参见 [composer](http://docs.phpcomposer.com/00-intro.html)。  
2）在 Lumen 框架目录下执行 `mkdir config` 命令，创建配置文件文件夹  
3）`cd config` 进入配置文件夹，下载文件系统的配置文件 `wget https://raw.githubusercontent.com/laravel/laravel/master/config/filesystems.php`   
## 开启  
在 Lumen 框架的 bootstrap/app.php 中添加服务提供者并加载配置文件：  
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
// $app->register(Maatwebsite\Excel\ExcelServiceProvider::class);
$app->register(Illuminate\Filesystem\FilesystemServiceProvider::class);
...
$app->configure('filesystems');
return $app;
```

---
总结参考自  
[1]:[Lumen Storage](https://laracasts.com/discuss/channels/lumen/lumen-storage)  
[2]:[Adding Laravel's Storage facade into Lumen](https://nicksilvestro.net/2016/05/28/adding-laravels-storage-facade-into-lumen/)