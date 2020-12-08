### Заготовка под новый сайт
https://camouf.ru/club/user/1/blog/201/

https://github.com/camouf/Bitrix-fish-site
### Компонент: вывод разделов инфоблока с элементами
https://camouf.ru/club/user/1/blog/202/
### Компонент: оформление заказа (старый, простой, быстрый)
https://camouf.ru/club/user/1/blog/77/

Компонент можно штатный использовать, просто в настройках галку поставить "Использовать совместимость с предыдущим шаблоном"
### Компонент: catalog.section.list иерархический вид
добавляем result_modifier.php

```

<?if (!defined("B_PROLOG_INCLUDED") || B_PROLOG_INCLUDED!==true)die();?>

<?
$arSections = array();
//echo "<pre>";print_r($arResult);echo "</pre>";
foreach ($arResult["SECTIONS"] as $key => $arSection)
{
	/* Picture resize */
	/*if (is_array($arSection["PICTURE"]))
	{
		$arFileTmp = CFile::ResizeImageGet($arSection["PICTURE"], array("width" => 130, "height" => 130), BX_RESIZE_IMAGE_PROPORTIONAL_ALT, true);
		$arSection["PICTURE"]["RESIZE"] = array(
			"SRC" => $arFileTmp["src"],
			"WIDTH" => $arFileTmp["width"],
			"HEIGHT" => $arFileTmp["height"],
		);
	}*/
	
	/* Children sections */
	if ($arSection["IBLOCK_SECTION_ID"] > 0)
		$arSections[$arSection["IBLOCK_SECTION_ID"]]["CHILDREN"][$arSection["ID"]] = $arSection;
	else
	{
		$arSection["CHILDREN"] = array();
		$arSections[$arSection["ID"]] = $arSection;
	}
}

/* Return */
$arResult["SECTIONS"] = $arSections;
?>

```
### Безопасность
http://marketplace.1c-bitrix.ru/solutions/bitrix.xscan/ - поиск троянов

http://marketplace.1c-bitrix.ru/solutions/sng.secure/ - поиск вирусов (на базе bitrix.xscan)
### Рабочий htaccess с перенаправлениями
```

<IfModule mod_rewrite.c>
  Options +FollowSymLinks
  RewriteEngine On
  RewriteBase /
  # www to no www
  RewriteCond %{HTTP_HOST} ^www\.vione\.ru$ [NC]
  RewriteRule ^(.*)$ https://vione.ru/$1 [R=301,L]
  # index.php to no index.php
  RewriteRule ^(.*)index\.php$ $1 [R=301,L]
  # all no slash to with slash
  RewriteCond %{REQUEST_URI} !(.*)/$
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_URI} !\..+$
  RewriteRule ^(.*)$ $1/ [L,R=301]
  # http to https
  RewriteCond %{HTTPS} off
  RewriteCond %{HTTP:X-Forwarded-Proto} !https
  RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
	
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-l
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteCond %{REQUEST_FILENAME} !/bitrix/urlrewrite.php$
  RewriteRule ^(.*)$ /bitrix/urlrewrite.php [L]
  RewriteRule .* - [E=REMOTE_USER:%{HTTP:Authorization}]	
</IfModule>

```

### Подключение ресурса sftp/ssh как сетевого диска в Виндовс 10
https://github.com/billziss-gh/sshfs-win