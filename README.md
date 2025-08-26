"# runkit7" 

扩展安装
```
phpize
./configure
./configure --with-php-config=/www/server/php/71/bin/php-config
make
make install

php.ini
extension= runkit7.so
runkit.internal_override=1
```



```
var_dump(ini_get('disable_functions'));
// 获取扩展所有函数
print_r(get_extension_funcs('runkit7'));
try {
    // 检查runkit7扩展是否可用
    if (!extension_loaded('runkit7')) {
        die('请先安装runkit7扩展：pecl install runkit7');
    }

    // 移除重命名
    runkit_function_remove('swoole_get_mac_and_ip');
    runkit_function_add('swoole_get_mac_and_ip', '', '
        return [
            "ip" => "172.16.0.206",
            "mac" => "00:16:3e:01:49:86"
        ];
    ');
     print_r(swoole_get_mac_and_ip());
   
     require (__DIR__ . '/libs/lib_init.php');
    var_dump(swoole_get_mac_and_ip());
    exit;
} catch (\Exception $e) {
    print_r($e->getMessage());
}
```
