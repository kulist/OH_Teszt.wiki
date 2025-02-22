# Routing
`routes/web.php`

Kezdőlap '/' => EvaluateController::index

# Vezérlők
## EvaluateController
`app/Http/Controllers/EvaluateController`

### Változók
**STR_ERROR**

* Elérhetőség: public
* Típus: const array

Ez a változó tartalmazza a diákok eredményének kiértékelésekor esetleges hibákat.

### Függvények
**__faculty_requirements**

* Elérhetőség: private
* Argumentumok: void
* Visszatérés: array

Ebben a függvényben vannak definiálva a felsőoktatási intézmények tantárgykövetelményei. Az intézmény nevének gyorsabb kikeresése érdekében az Intézmény + Kar + Szak tömb kulcsként kerül definiálásra md5-ös hashként. Az _UniversityFaculty_ model _SetReruirementsBy_ metódusa ez alapján keresi ki a jelentkezéshez tartozó előkövetelményeket.

**index**:

* Elérhetőség: public
* Argumentumok: void
* Visszatérés: void

Erre a függvényre irányítja a Router a kezdőlapi kéréseket.
Itt kerülnek betöltésere és feldolgozásra a diákok érettségi eredményei és a kiválasztott felsőoktatási intézmény adatai.
A feldolgozás utána a diákok adatai egyesével kiértékelésre kerülnek, majd sorszámozva kiírásra kerülnek.

**_load_student_data**
* Elérhetőség: protected
* Argumentumok: 
1. input: mixed(null|array)
* Visszatérés: array

Ez a függvény hivatott a külső fájlban elhelyezett _array_ formátumú adatok feldolgozásáért. A forrás tömb alapján adatmodellek segítségével _objektum_-okat épít a diákok adatairól.

A mennyiben a függvény input argumentuma tömb formátumban kap adatot, ez esetben az kerül feldolgozásra, nem pedig a külső fájlban található adat.
Ezt a funkciót a teszteléshez használt _EvaluationTest_ osztály használja.

**_evaluate**
* Elérhetőség: protected
* Argumentumok: 
1. student: Student model
* Visszatérés: array['base', 'extra']

Ez a függvény végzi el a diák eredményeinek kiértékelését és a pontok számítását.
Elsőnek az alappontokat értékel ki a ___get_base_points_ metódus segítségével, amennyiben ezt teljesítette a diák a plusz pontokat is kiértékeli a ___get_extra_points_ metódus segítségével.

**__get_base_points**
* Elérhetőség: private
* Argumentumok: 
1. student: Student model
2. base_point: ref float
* Visszatérés: int

Ez a függvény értékeli ki a kötelező 3 alaptantárgyból szerzett eredményeket. (20p alatt nem teljesített és a vizsga nem érvényes).
Itt kerül kiértékelésre a felsőoktatási intézmény által megkövetelt tantárgy is a ___get_base_points_required_ metódus segítségével.
Valamint legvégül is értékelődik ki a felsőoktatási intézmény által megkövetelt választható tantárgy is a ___get_base_points_required_optional_ metódus segítségével.

**__get_base_points_required**
* Elérhetőség: private
* Argumentumok: 
1. student: Student model
2. base_point: ref float
* Visszatérés: int

Itt kerül kiértékelésre a felsőoktatási intézmény által kívánt kötelező tantárgy(ak). A program végig iterálja a kötelező tárgyak listáját és kikeresi a diák által teljesített vizsgál listájából a megkövetelt szint figyelembevételével.

**__get_base_points_required_optional**
* Elérhetőség: private
* Argumentumok: 
1. student: Student model
2. base_point: ref float
* Visszatérés: int

Ez a függvény ellenőrzi a felsőoktatási intézmény által megkövetelt szabadon választható tárgyának teljesítését. A függvény figyelembeveszi, hogy ha több vizsga is megfelelne az adott felsőoktatási intézménynek, akkor a magasabb pontszámú kerül kiválasztásra.

**__get_base_extra_points**
* Elérhetőség: private
* Argumentumok: 
1. student: Student model
2. extra_point: ref float
* Visszatérés: int

Ebben a függvényben futjuk végig a diák extra teljesítménye (Emeltszintű vizsga, Nyelvvizsga) után járó pontokat. Az emeltszintért járó extra pontok már a vizsgák eredményének kiértékelésekor hozzá lesznek adva. Ebben a függvényben azt kell vizsgálni, hogy ha egy diák ugyanabból a nyelvből többszintű vizsgát tett, akkor a magasabb pontszám kerüljön kiértékelésre.

A maximális pontszám 100p-ban is itt kerül szabályozásra.

# Modellek
## Student
### Paraméterek

## UniversityFaculty
### Paraméterek

## Exam
### Paraméterek

## ExtraPoint
### Paraméterek

# Tesztek
## EvaluationTest
