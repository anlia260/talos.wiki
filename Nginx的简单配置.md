日常开发中，项目开发完成后。我们一般会进行本地的回归测试，就是在本地验证构建后的代码是否正常工作。

这个时候我会使用到nginx，以下是简单到配置。


```
server {
        listen 10086;
        server_name talos.com;

        location / {
                root ~/talos/build;
                autoindex on;
                client_max_body_size    1000m;
        }

        location ^~ /api/ {
                proxy_pass http://amp.fudoor.net/mock/5b5ea7a0364ac83268a1fe70;
        }

}
```