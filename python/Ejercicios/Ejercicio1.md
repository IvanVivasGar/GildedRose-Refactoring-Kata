Refactorización Segura con Gilded Rose
Visión General
Campo	Detalle
Nombre	
Refactorización Segura sobre Código Legacy: Gilded Rose Kata  

Duración total	
4-6 horas (divisible en 3 módulos independientes)  

Modalidad	
Presencial o remota / Individual  

Nivel	
Junior — Senior (con variantes de dificultad)  

Prerrequisitos	
Conocimiento básico del lenguaje elegido, Git, IDE con soporte de refactoring automático  

Contexto pedagógico: ¿Por qué Gilded Rose?

Gilded Rose es un kata diseñado específicamente para simular la situación más común en la vida real de un desarrollador: encontrarse con código legacy sin tests que hay que modificar de forma segura. El reto no es reescribir el código desde cero, sino aprender a:  

Entender código que no escribiste.  

Construir una red de seguridad (tests) antes de tocar nada.  

Mejorar el diseño en pasos pequeños y verificables.  

Solo después de todo lo anterior, añadir la nueva funcionalidad.  

Distinción fundamental del kata: Refactorizar y añadir funcionalidad son dos actividades separadas y secuenciales. Refactorizar significa mejorar la estructura interna del código sin alterar su comportamiento observable. Añadir el ítem "Conjured" es la nueva funcionalidad que solo se implementa tras completar la refactorización. Mezclar ambas actividades es precisamente el error que esta actividad enseña a evitar.  

Estructura Modular de la Actividad

MÓDULO 1 (90 min)	MÓDULO 2 (90-120 min)	MÓDULO 3 (60-90 min)
Análisis y Tests de Caracterización  

Refactorización en Micro-pasos  

Nueva Funcionalidad "Conjured" + Retro  

MÓDULO 1 — Comprensión del Código y Red de Seguridad
⏱ Duración estimada: 90 minutos

  

Objetivos de aprendizaje

Al finalizar este módulo, el alumno será capaz de:  

Leer y mapear código legacy identificando sus code smells concretos.  

Distinguir entre leer los requisitos y leer el código (pueden diferir).  

Construir tests de caracterización que documenten el comportamiento actual, no el ideal.  

Configurar y ejecutar Approval Tests con TextTest como alternativa a los tests unitarios manuales.  

Paso 1.1 — Preparación del entorno (15 min)

Instrucciones para el alumno:

  

Crea un nuevo fork de: [https://github.com/emilybache/GildedRose-Refactoring-Kata](https://github.com/emilybache/GildedRose-Refactoring-Kata)

  
Clona el fork del repositorio:  

```bash
git clone https://github.com/<tu-fork>/GildedRose-Refactoring-Kata.git
cd GildedRose-Refactoring-Kata
```
Elige el directorio de tu lenguaje preferido. Para equipos heterogéneos se recomienda Python, Java o TypeScript por su ecosistema de testing maduro. Ejemplos:  

```bash
cd python # o cd Java, cd TypeScript, etc.
```
Verifica que el proyecto compila y que el test de inicio (que viene fallando) puede ejecutarse:  

Python: python -m pytest gilded_rose_test.py -v

  
Java (Maven): mvn test

  
TypeScript: npm install && npm test

  
Crea una rama de trabajo:  

```bash
git checkout -b practica/refactoring-gilded-rose
# ó
git switch -c practica/refactoring-gilded-rose
```

Paso 1.2 — Lectura de requisitos y análisis inicial (20 min)

Instrucciones para el alumno:

  


Lee detenidamente el archivo GildedRoseRequirements.md (o es.md en español) y responde por escrito las siguientes preguntas antes de mirar el código:  

¿Cuántos tipos de ítems diferentes se mencionan? ¿Cuál es el comportamiento de cada uno?  

¿Qué significa sellin? ¿Qué significa quality? ¿Cuáles son sus límites?  

¿Cuál es la restricción más importante sobre la clase Item?  

¿Qué nuevo ítem hay que implementar al final del kata?  

Reglas de negocio clave que debes identificar:

Ítem	Comportamiento especial
Normal	
quality baja 1 por día; 2 por día tras sellin=0

  
Aged Brie	
quality sube con el tiempo  

Sulfuras, Hand of Ragnaros	
Nunca cambia; quality siempre 80; no se puede modificar  

Backstage passes to a TAFKAL80ETC concert	
Sube 1 por día; +2 si sellin≤10; +3 si sellin≤5; cae a 0 tras el concierto  

Conjured (nuevo)	
Degrada el doble de rápido que un ítem normal  

Restricción crítica: No puedes modificar la clase Item ni su propiedad items en GildedRose. El goblin del rincón te atacará. Esta restricción es intencional: simula el mundo real donde no puedes tocar ciertas clases compartidas o de terceros.  

Paso 1.3 — Análisis del código legacy: identificación de code smells (20 min)

Instrucciones para el alumno:

  


Abre el archivo principal (gilded_rose.py, GildedRose.java, gilded_rose.ts, etc.) y completa la siguiente ficha de análisis:  

Ficha de análisis de código legacy:

  

OLORES DE CÓDIGO detectados:

  

[ ] Método demasiado largo (> 20 líneas sin separación lógica)  

[ ] Condicionales anidados (profundidad > 3)  

[ ] Números mágicos (valores literales sin nombre)  

[ ] Strings literales repetidos ("Aged Brie", "Sulfuras", etc.)  

[ ] Falta de abstracción (toda la lógica en un solo lugar)  

[ ] Variables con nombres poco descriptivos  

Otros que identifiques: __________  

PUNTOS DE CAMBIO (dónde añadirías "Conjured"):

  

Línea aproximada: _____  

¿Qué riesgo tiene modificar ahí directamente? _____  

DEPENDENCIAS:

  

¿Qué clases/structs usa Gilded Rose? _____  

¿Quién llama a updateQuality()? _____  

PREGUNTAS SIN RESPUESTA en el código:

  

¿Qué pasa si quality es negativa al entrar? _____  

¿Qué pasa con un nombre de ítem desconocido? _____  

Paso 1.4 — Construcción de la red de seguridad (35 min)

Opción A: Approval Tests con TextTest (recomendada para cualquier nivel)

TextTest es una herramienta de approval testing basada en texto incluida en el repositorio. Genera una salida del programa y la guarda como "golden master". Cualquier cambio posterior que altere la salida romperá el test.  

Instala TextTest siguiendo las instrucciones del README de texttests.  

Ejecuta el script de arranque:  

En Linux/Mac: ./start_texttest.sh

  
En Windows: start_texttest.bat

  
Aprueba la salida inicial como "golden master"; esta es tu línea base.  

Verifica que cualquier cambio mínimo en el código hace fallar el test.

Opción B: Tests de caracterización manuales (recomendada para profundizar)

Escribe tests unitarios que documenten el comportamiento actual del código, no el deseado:

```python
# Ejemplo en Python tests de caracterización
class TestGildedRose:
    def test_normal_item_quality_decreases_by_1_before_sell_date(self):
        items = [Item("Normal Item", sellIn=10, quality=20)]
        gr = GildedRose(items)
        gr.update_quality()
        assert items[0].quality == 19
        assert items[0].sell_in == 9

    def test_normal_item_quality_decreases_by_2_after_sell_date(self):
        items = [Item("Normal Item", sellIn=0, quality=20)]
        gr = GildedRose(items)
        gr.update_quality()
        assert items[0].quality == 18

    def test_quality_never_goes_below_zero(self):
        items = [Item("Normal Item", sellIn=5, quality=0)]
        gr = GildedRose(items)
        gr.update_quality()
        assert items[0].quality == 0

    def test_aged_brie_increases_quality_over_time(self):
        items = [Item("Aged Brie", sellIn=5, quality=10)]
        gr = GildedRose(items)
        gr.update_quality()
        assert items[0].quality == 11

    def test_quality_never_exceeds_50(self):
        items = [Item("Aged Brie", sellIn=5, quality=50)]
        gr = GildedRose(items)
        gr.update_quality()
        assert items[0].quality == 50

    def test_sulfuras_never_changes(self):
        items = [Item("Sulfuras, Hand of Ragnaros", sellIn=0, quality=80)]
        gr = GildedRose(items)
        gr.update_quality()
        assert items[0].quality == 80
        assert items[0].sell_in == 0

    def test_backstage_pass_quality_drops_to_zero_after_concert(self):
        items = [Item("Backstage passes to a TAFKAL80ETC concert", sellIn=0, quality=20)]
        gr = GildedRose(items)
        gr.update_quality()
        assert items[0].quality == 0
#... añade al menos 2 casos para cada tipo de ítem
```

**Criterio de suficiencia:** La suite de tests de caracterización debe cubrir al menos un caso por cada rama significativa del código (mínimo 10-12 tests). Si un test falla, es porque descubriste un comportamiento que no conocías, no porque tu refactoring sea incorrecto.

---

**Commit obligatorio al finalizar el Módulo 1:**
```bash
git add .
git commit -m "test: add characterization tests as safety net"
```
