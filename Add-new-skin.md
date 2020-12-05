# Добавление своего скина.
Требования: настроенный [OLA - Open Limit Adjuster](https://www.mixmods.com.br/2014/09/iiivcsa-open-limit-adjuster.html) или [fastman92 limit adjuster](https://www.mixmods.com.br/2015/09/fastman92-limit-adjuster.html)
1. Скачиваете скин нужный вам скин, и помещаете его в новую папку modloader.
2. Переименовываете его как вам нравится(главное чтобы название не было занято игрой).
3. Затем открываете SAMP.ide `(можно любой другой .ide с категорией peds или создайте эту категорию, например, в multiobj.ide)`
4. Спускаетесь в самый низ, копируете строку `313, FATHECK2, FATHECK2 , CIVMALE, STAT_TOUGH_GUY, man, 0,1, null,7,0,PED_TYPE_GEN,VOICE_GEN_NOVOICE ,VOICE_GEN_NOVOICE` и вставляете в категорию peds. Где 313 это ид нового скина([можно узнать тут](https://raw.githubusercontent.com/dmitriyewich/Personal-Skin-Changer/main/invalidID.txt)), FATHECK2 название скина.
4. Открываете новый .ide файл любым блокнотом, 313, FATHECK2, FATHECK2, ид заменяете на другой незанятый(можно узнать во вкладке "Незанятые игрой иды" или другим известным вам способом), название скина заменяете на ваше.
5. Заходите в игру, прописываете /fskin
6. Пишите свой ник и ид нового скина
7. Привязываете скин
8. Готово, вы переродились с индивидуальной внешностью.