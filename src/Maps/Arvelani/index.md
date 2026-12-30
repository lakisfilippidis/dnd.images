---
layout: base.njk
title: "Арвелани и окрестности"
bodyClass: "map-page"
---

<p><a href="../Mgvareti/">&larr; Карта Мгварети</a></p>
<h1>Арвелани</h1>
<p>Небольшой укреплённый городок горного клана Арвелани. Каменная стена и родовые башни возвышаются над речной долиной; на другом берегу расположилось пастушеское поселение клана Мцхерани. Через долину проходит торговая дорога, ведущая к горному перевалу. В окрестных лесах и на склонах гор сохранились древние тропы и святилища.</p>
<div class="container">
    <div class="map-container" style="width: min(98vw, 1200px); margin: 0 auto;">
        <map-canvas>
            <img eleventy:ignore src="map.jpg" alt="Карта долины Арвелани и Мцхерани">
        </map-canvas>
        <a href="#arvelani" class="map-label" style="left: 19.2%; top: 44.6%; translate: -50% -50%; max-width: 23%; text-align: center; line-height: 1.15; font-size: clamp(0.7rem, 1.45vw, 1.15rem); color: white; text-shadow: 0 1px 3px #000, 1px 1px 2px #000, -1px -1px 2px #000;">Арвелани</a>
        <a href="#mtskherani" class="map-label" style="left: 77.1%; top: 58.5%; translate: -50% -50%; max-width: 23%; text-align: center; line-height: 1.15; font-size: clamp(0.7rem, 1.45vw, 1.15rem); color: white; text-shadow: 0 1px 3px #000, 1px 1px 2px #000, -1px -1px 2px #000;">Мцхерани</a>
        <a href="#mountain-pass" class="map-label" style="left: 89.4%; top: 29.8%; translate: -50% -50%; max-width: 23%; text-align: center; line-height: 1.15; font-size: clamp(0.7rem, 1.45vw, 1.15rem); color: white; text-shadow: 0 1px 3px #000, 1px 1px 2px #000, -1px -1px 2px #000;">Закрытый перевал</a>
        <a href="#ravaged-pasture" class="map-label" style="left: 87.5%; top: 83.5%; translate: -50% -50%; max-width: 23%; text-align: center; line-height: 1.15; font-size: clamp(0.7rem, 1.45vw, 1.15rem); color: white; text-shadow: 0 1px 3px #000, 1px 1px 2px #000, -1px -1px 2px #000;">Разорённое пастбище</a>
        <a href="#old-shrine" class="map-label" style="left: 50.3%; top: 32.7%; translate: -50% -50%; max-width: 23%; text-align: center; line-height: 1.15; font-size: clamp(0.7rem, 1.45vw, 1.15rem); color: white; text-shadow: 0 1px 3px #000, 1px 1px 2px #000, -1px -1px 2px #000;">Святилище Дэва</a>
        <a href="#shepherd-hut" class="map-label" style="left: 73.6%; top: 38.7%; translate: -50% -50%; max-width: 23%; text-align: center; line-height: 1.15; font-size: clamp(0.7rem, 1.45vw, 1.15rem); color: white; text-shadow: 0 1px 3px #000, 1px 1px 2px #000, -1px -1px 2px #000;">Пастуший домик</a>
        <a href="#mountain-cave" class="map-label" style="left: 16.3%; top: 12.7%; translate: -50% -50%; max-width: 23%; text-align: center; line-height: 1.15; font-size: clamp(0.7rem, 1.45vw, 1.15rem); color: white; text-shadow: 0 1px 3px #000, 1px 1px 2px #000, -1px -1px 2px #000;">Горная пещера</a>
        <a href="#forest-shrine" class="map-label" style="left: 62.5%; top: 17.1%; translate: -50% -50%; max-width: 23%; text-align: center; line-height: 1.15; font-size: clamp(0.7rem, 1.45vw, 1.15rem); color: white; text-shadow: 0 1px 3px #000, 1px 1px 2px #000, -1px -1px 2px #000;">Лесное капище</a>
        <a href="#old-ruins" class="map-label" style="left: 86.7%; top: 9.7%; translate: -50% -50%; max-width: 23%; text-align: center; line-height: 1.15; font-size: clamp(0.7rem, 1.45vw, 1.15rem); color: white; text-shadow: 0 1px 3px #000, 1px 1px 2px #000, -1px -1px 2px #000;">Заброшенные руины</a>
    </div>
</div>

<div class="town-container" style="width: min(98vw, 1200px); margin: 0 auto;">
    <div id="arvelani" class="town-description">
        <h2>Арвелани</h2>
        <p>Укреплённое поселение клана Арвелани. Каменные дома, родовые башни и усадьба главы клана расположены на холме над рекой.</p>
    </div>
    <div id="mtskherani" class="town-description">
        <h2>Мцхерани</h2>
        <p>Пастушеское поселение на противоположном берегу реки. Здесь расположены дома, загоны, амбары и сторожевая башня клана Мцхерани.</p>
    </div>
    <div id="mountain-pass" class="town-description">
        <h2>Закрытый перевал</h2>
        <p>Узкий горный проход, через который караванная дорога покидает долину. Путь перекрыт из-за распри между кланами.</p>
    </div>
    <div id="ravaged-pasture" class="town-description">
        <h2>Разорённое пастбище</h2>
        <p>Отдалённый загон для скота. Ограда местами разрушена, на заснеженной земле видны следы недавнего беспорядка.</p>
    </div>
    <div id="old-shrine" class="town-description">
        <h2>Святилище Дэва</h2>
        <p>Древнее святилище у горной тропы. Здесь жители обоих кланов издавна оставляли подношения духу-хранителю долины.</p>
    </div>
    <div id="shepherd-hut" class="town-description">
        <h2>Пастуший домик</h2>
        <p>Одинокий домик и небольшой загон на окраине леса, служащие пристанищем для пастухов вдали от поселения.</p>
    </div>
    <div id="mountain-cave" class="town-description">
        <h2>Горная пещера</h2>
        <p>Тёмный вход в высоких скалах. К нему ведёт узкая извилистая тропа через лесистый склон.</p>
    </div>
    <div id="forest-shrine" class="town-description">
        <h2>Лесное капище</h2>
        <p>Одинокий древний камень среди густых елей, вдали от основных дорог долины.</p>
    </div>
    <div id="old-ruins" class="town-description">
        <h2>Заброшенные руины</h2>
        <p>Остатки старой каменной постройки на лесной поляне в верхней части долины. К руинам можно добраться по горной тропе.</p>
    </div>
</div>
