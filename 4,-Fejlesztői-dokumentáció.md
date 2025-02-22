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
> input: mixed(null|array)
* Visszatérés: array

Ez a függvény hivatott a külső fájlban elhelyezett _array_ formátumú adatok feldolgozásáért. A forrás tömb alapján adatmodellek segítségével _objektum_-okat épít a diákok adatairól.

A mennyiben a függvény input argumentuma tömb formátumban kap adatot, ez esetben az kerül feldolgozásra, nem pedig a külső fájlban található adat.
Ezt a funkciót a teszteléshez használt _EvaluationTest_ osztály használja.

# Modellek


# Tesztek
