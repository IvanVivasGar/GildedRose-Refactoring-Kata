MÓDULO 2 — Refactorización en Micro-pasos   

⏱ Duración estimada: 90–120 minutos   

Objetivos de aprendizaje   

Al finalizar este módulo, el alumno será capaz de:   

Aplicar refactorizaciones mecánicas usando las herramientas del IDE.   

Verificar con los tests tras cada micro-paso que el comportamiento no ha cambiado.   

Identificar cuándo una refactorización simple es suficiente y cuándo se necesita un patrón de diseño.   

Respetar la restricción de no modificar la clase Item.   

Paso 2.1 — Regla de oro: ejecuta los tests antes de cada cambio (5 min)   

Antes de modificar una sola línea de código de producción, ejecuta los tests y confirma que todos pasan (están en verde). Verde → cambio → verde. Este es el ciclo de vida de la refactorización segura.   

Nivel Básico (Junior) — Micro-pasos de extracción   

Micro-paso B1: Extraer constantes para los strings mágicos (10 min)   

```python
# ANTES
if item.name == "Aged Brie":

# DESPUÉS
AGED_BRIE = "Aged Brie"
SULFURAS = "Sulfuras, Hand of Ragnaros"
BACKSTAGE_PASSES = "Backstage passes to a TAFKAL80ETC concert"

if item.name == AGED_BRIE:
```
✅ Ejecuta los tests. Deben seguir en verde. git commit -m "refactor: extract string constants for item names"   

Micro-paso B2: Extraer métodos para cada tipo de ítem (20 min)   

Identifica los bloques de lógica dentro del if/elif/else y extrae cada uno a un método privado con nombre descriptivo:   

```python
def _update_aged_brie(self, item):
    if item.quality < 50:
        item.quality += 1
    item.sell_in -= 1
    if item.sell_in < 0 and item.quality < 50:
        item.quality += 1

def _update_backstage_pass(self, item):
    # lógica del backstage pass

def _update_normal_item(self, item):
    # lógica del ítem normal

def _is_sulfuras(self, item):
    return item.name == SULFURAS
```
✅ Ejecuta los tests tras cada extracción. Commit tras cada método extraído.   

Micro-paso B3: Simplificar condicionales anidados (20 min)   

Usa cláusulas de guarda para eliminar el anidamiento:   

```python
# ANTES (anidado)
def update_quality(self):
    for item in self.items:
        if item.name != "Aged Brie" and item.name != "Backstage passes...":
            if item.quality > 0:
                if item.name != "Sulfuras...":
                    item.quality -= 1
        # ...

# DESPUÉS (con cláusula de guarda)
def update_quality(self):
    for item in self.items:
        if self._is_sulfuras(item):
            return  # no hacer nada
        self._update_item(item)
```
✅ Ejecuta los tests. Commit.   

Nivel Intermedio — Consolidar la lógica   

Micro-paso I1: Extraer la lógica a una clase separada (20 min)   

Crea una clase GildedRoseUpdater o usa el patrón Template Method extrayendo la lógica de actualización a métodos que pueden ser sobreescritos:   

```python
class ItemUpdater:
    def update(self, item):
        self._update_sell_in(item)
        self._update_quality(item)

    def _update_sell_in(self, item):
        item.sell_in -= 1

    def _update_quality(self, item):
        # comportamiento por defecto
        if item.quality > 0:
            item.quality -= 1
        if item.sell_in < 0 and item.quality > 0:
            item.quality -= 1
```
✅ Ejecuta los tests. Commit.   

Nivel Avanzado (Senior) — Patrón Strategy / Polimorfismo   

Micro-paso A1: Reemplazar condicionales con polimorfismo (40 min)   

Implementa el patrón Strategy creando una clase por cada tipo de comportamiento. Recuerda: no puedes modificar Item, así que encapsulas el comportamiento en clases separadas que trabajan con el Item sin heredar de él.   

```python
# Jerarquía de clases de comportamiento
class ItemUpdater:
    def __init__(self, item):
        self.item = item
    def update(self):
        raise NotImplementedError

class NormalItemUpdater(ItemUpdater):
    def update(self):
        self.item.sell_in -= 1
        degradation = 2 if self.item.sell_in < 0 else 1
        self.item.quality = max(0, self.item.quality - degradation)

class AgedBrieUpdater(ItemUpdater):
    def update(self):
        self.item.sell_in -= 1
        improvement = 2 if self.item.sell_in < 0 else 1
        self.item.quality = min(50, self.item.quality + improvement)

class SulfurasUpdater(ItemUpdater):
    def update(self):
        pass  # Sulfuras nunca cambia

class BackstagePassUpdater(ItemUpdater):
    def update(self):
        self.item.sell_in -= 1
        if self.item.sell_in < 0:
            self.item.quality = 0
        elif self.item.sell_in < 5:
            self.item.quality = min(50, self.item.quality + 3)
        elif self.item.sell_in < 10:
            self.item.quality = min(50, self.item.quality + 2)
        else:
            self.item.quality = min(50, self.item.quality + 1)

# Factory para seleccionar el updater correcto
class UpdaterFactory:
    _registry = {
        AGED_BRIE: AgedBrieUpdater,
        SULFURAS: SulfurasUpdater,
        BACKSTAGE_PASSES: BackstagePassUpdater,
    }
    @classmethod
    def for_item(cls, item):
        updater_class = cls._registry.get(item.name, NormalItemUpdater)
        return updater_class(item)

# GildedRose simplificada
class GildedRose:
    def __init__(self, items):
        self.items = items
    def update_quality(self):
        for item in self.items:
            UpdaterFactory.for_item(item).update()
```
✅ Ejecuta todos los tests. Deben seguir en verde sin ninguna modificación. git commit -m "refactor: replace conditionals with polymorphism (Strategy pattern)"   

Micro-paso A2: Revisión SOLID (15 min)   

Evalúa el diseño resultante frente a los principios SOLID:   

S (Single Responsibility): ¿Cada clase tiene una sola razón de cambio?   

O (Open/Closed): ¿Se puede añadir un nuevo tipo de ítem sin modificar el código existente? (Solo añadiendo una nueva clase y registrándola en el factory).   

L (Liskov): ¿Cada ItemUpdater puede sustituir a la clase base sin cambiar el comportamiento esperado?   

D (Dependency Inversion): ¿GildedRose depende de la abstracción ItemUpdater o de implementaciones concretas?   

🎯 Señal de éxito: El método update_quality() de GildedRose no debería contener ningún if relacionado con el nombre del ítem. Toda la lógica condicional ha desaparecido del orquestador.
