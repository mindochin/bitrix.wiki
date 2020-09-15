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