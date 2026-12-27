# Promolet.it OSM export (Italy)

Еженедельная выгрузка из OpenStreetMap для [карты магазинов](https://promolet.it/negozi/) сайта Promolet.it: магазины итальянских сетей
(список — `chains.json`), торговые центры и ориентиры (вокзалы, автовокзалы, рынки, муниципалитеты, больницы, почта, церкви, музеи).

Раз в неделю, в субботу вечером (запасной запуск — во вторник), GitHub Actions скачивает выгрузку Италии с [Geofabrik](https://download.geofabrik.de/europe/italy.html),
отбирает нужные объекты утилитой [osmium](https://osmcode.org/osmium-tool/), обрезает по границе страны (20 регионов, admin_level=4),
`build.php` пишет файлы в формате ответа Overpass API (`food.json`, `other.json`, `places.json`, `meta.json`) и публикует их на GitHub Pages.
Магазинам без номера дома дописывается адрес здания.

Список сетей меняется в коде сайта: `app/Stores/Import/Seed.php` → `php docs/osm-export-it/chains.php` → `chains.json` сюда.
В `meta.json` поле `missed` — самые частые бренды вне списка.

Данные © участники [OpenStreetMap](https://www.openstreetmap.org/copyright), лицензия ODbL.
