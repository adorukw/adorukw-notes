# Adminer 在 Nginx + PHP-FPM 下 404/500 问题修复记录

## 问题描述

访问 `http://localhost/adminer/index.php` 返回 404，修改配置后变为 500，页面加载后 JS/CSS 资源报错。

## 根因分析

1. `web` 配置缺少 `root` 指令，nginx 无法定位文件
2. `location /` 使用 `return 200` 硬编码 HTML，拦截了所有静态资源请求
3. `/var/www/html/adminer/index.php` 是符号链接，PHP 相对路径引用失败（`DOCUMENT_ROOT` 与实际文件路径不匹配）
4. `externals` 目录下的 `jush` 是符号链接，指向 web root 外部，nginx 不跟踪跨目录符号链接
5. adminer 代码引用了不存在的 `jush-dark.css` 文件

## 修复步骤

### 1. 修改 Nginx 配置

编辑 `/etc/nginx/sites-available/web`，将 `location /` 从硬编码 HTML 改为从磁盘读取文件：

```nginx
server {
    listen 80;
    server_name localhost;

    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    }

    # ... 其他 location 配置保持不变
}
```

### 2. 替换 adminer 符号链接为真实文件

```bash
sudo rm -rf /var/www/html/adminer
sudo cp -r /usr/share/adminer/adminer /var/www/html/adminer
```

### 3. 复制缺失的 externals 目录

```bash
sudo cp -r /usr/share/adminer/externals /var/www/html/externals
```

### 4. 替换 jush 符号链接为真实文件

```bash
sudo rm /var/www/html/externals/jush
sudo cp -r /usr/share/javascript/jush /var/www/html/externals/jush
```

### 5. 创建缺失的 jush-dark.css（可选，消除 404 报错）

```bash
sudo touch /var/www/html/externals/jush/jush-dark.css
```

### 6. 验证并重载 Nginx

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## 最终文件结构

```
/var/www/html/
├── adminer/          # adminer 真实文件（非符号链接）
│   ├── index.php
│   ├── include/
│   ├── drivers/
│   └── ...
└── externals/
    ├── jush/         # 真实文件（非符号链接）
    │   ├── jush.css
    │   ├── jush.js
    │   ├── jush-dark.css  # 空文件
    │   └── modules/
    ├── JsShrink/
    └── PhpShrink/
```
