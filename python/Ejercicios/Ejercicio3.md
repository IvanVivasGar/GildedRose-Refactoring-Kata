MÓDULO 3 — Nueva Funcionalidad: "Conjured" + Retrospectiva   

⏱ Duración estimada: 60–90 minutos   

Objetivos de aprendizaje   

Al finalizar este módulo, el alumno será capaz de:   

Experimentar la diferencia entre añadir funcionalidad en código legacy vs. código refactorizado.   

Escribir tests dirigidos (TDD) para la nueva funcionalidad.   

Reflexionar sobre el proceso y articular qué técnicas aplicó y por qué.   

Paso 3.1 — Test primero para "Conjured" (15 min)   

Ahora sí: es el momento de la nueva funcionalidad. Antes de escribir el código de producción, escribe el test:   

```python
def test_conjured_item_degrades_twice_as_fast_before_sell_date(self):
    items = [Item("Conjured Mana Cake", sellIn=5, quality=20)]
    gr = GildedRose(items)
    gr.update_quality()
    assert items[0].quality == 18  # degrada 2 por día (el doble que normal)

def test_conjured_item_degrades_four_times_after_sell_date(self):
    items = [Item("Conjured Mana Cake", sellIn=0, quality=20)]
    gr = GildedRose(items)
    gr.update_quality()
    assert items[0].quality == 16  # degrada 4 por día tras sell date

def test_conjured_quality_never_below_zero(self):
    items = [Item("Conjured Mana Cake", sellIn=5, quality=1)]
    gr = GildedRose(items)
    gr.update_quality()
    assert items[0].quality == 0
```
Los tests deben fallar (rojo). Eso es correcto: es el punto de partida de TDD.   

Paso 3.2 — Implementa "Conjured" (20 min)   

En la versión con polimorfismo (senior):   

```python
class ConjuredItemUpdater(ItemUpdater):
    def update(self):
        self.item.sell_in -= 1
        degradation = 4 if self.item.sell_in < 0 else 2
        self.item.quality = max(0, self.item.quality - degradation)

# Registrar en el factory — sin modificar ninguna clase existente
UpdaterFactory._registry["Conjured Mana Cake"] = ConjuredItemUpdater
```
En la versión básica (junior):   

```python
elif item.name.startswith("Conjured"):
    item.quality = max(0, item.quality - (4 if item.sell_in < 0 else 2))
    item.sell_in -= 1
```
✅ Ejecuta todos los tests. Deben estar en verde. git commit -m "feat: add Conjured item support"   

💡 Reflexión pedagógica en voz alta: Compara la facilidad de añadir "Conjured" en la versión refactorizada vs. lo que habría supuesto en el código legacy original. En la versión con polimorfismo, solo añades una clase y una línea en el registry. El resto del sistema no se toca.   

Paso 3.3 — Retrospectiva del actividad (20–30 min)   

El instructor facilita una retrospectiva con las siguientes preguntas:   

Para todo el grupo:   

¿Qué parte del proceso fue la más incómoda? ¿Por qué?   

¿Hubo algún momento en que el test falló inesperadamente? ¿Qué revelaba ese fallo?   

¿Cuál fue la diferencia entre escribir tests de caracterización y tests de TDD?   

Para reflexión individual (5 min de escritura):   

Describe en 3 líneas la estrategia que seguiste.   

¿Qué harías diferente si repitieras el kata?   

¿Qué técnica de este actividad puedes aplicar en tu proyecto actual?   

Variantes y Niveles de Dificultad   

🟢 Nivel Junior — "La Primera Vez con Legacy"   

Alcance: Módulos 1 y la primera parte del Módulo 2 (pasos B1, B2, B3).   

Meta: Conseguir una suite de tests de caracterización sólida y extraer la lógica a métodos con nombres descriptivos.   

No se requiere: Implementar el patrón Strategy ni el factory.   

Entregable: Código con métodos extraídos, sin condicionales anidados de más de 2 niveles, tests en verde.   

🟡 Nivel Intermedio   

Alcance: Todos los módulos hasta el paso I1.   

Meta: Extraer comportamientos a clases separadas sin llegar al polimorfismo completo.   

Entregable: Clases de comportamiento, tests en verde, "Conjured" implementado.   

🔴 Nivel Senior — "El Diseño que Escala"   

Alcance: Todos los módulos incluidos los pasos A1 y A2.   

Meta: Diseño con polimorfismo que cumpla Open/Closed principle. Añadir "Conjured" debe demostrar que el sistema es extensible sin modificación.   

Reto adicional: ¿Puedes hacer que el factory sea configurable desde fuera (inyección de dependencias) para que el sistema sea testeable con dobles de prueba?   

🔵 Variante Avanzada — "Mob Programming con Restricciones"   

Modalidad: Mob completo (5–8 personas, 1 teclado, rotación cada 7 minutos).   

Restricción extra: El mob no puede discutir el diseño antes de codificar.   

Solo puede hablar quien no tiene el teclado (navigator/observers guían al driver).   

Objetivo: Practicar la toma de decisiones colectiva sobre código legacy bajo presión de tiempo.   

Adaptaciones para Pair y Mob Programming   

Pair Programming   

Driver/Navigator: Rotar cada 15–20 minutos o después de cada commit.   

Dinámica recomendada: Navigator lee el requisito en voz alta → driver escribe el test → navigator revisa → driver refactoriza.   

En el Módulo 1, el navigator completa la ficha de análisis mientras el driver explora el código.   

Mob Programming   

Usar un timer visible (pomodoro de 7 minutos por turno de driver).   

El resto del grupo actúa como navigators: pueden sugerir pero no tocar el teclado.   

Proyectar el código y los tests en una pantalla compartida.   

Hacer una retrospectiva de 5 minutos entre módulos.   

Un miembro del mob actúa como "Product Owner": solo responde preguntas sobre los requisitos, no sobre la implementación.   

Recursos Adicionales   

Vídeos:   

Why Developers LOVE The Gilded Rose Kata — Emily Bache   

Gilded Rose Kata, Hands-on (Java) — Emily Bache   

Artículos:   

Writing Good Tests for the Gilded Rose Kata — Emily Bache   

Refactor This: The Gilded Rose Kata (Bobby Johnson, Wayback Machine)   

Why Most Solutions to Gilded Rose Miss The Bigger Picture (Wayback Machine)   

Herramientas:   

TextTest — Approval Testing Tool   

ApprovalTests library (Java/C#/Python)   

Libros:   

Working Effectively with Legacy Code — Michael Feathers (referencia fundamental)   

Refactoring: Improving the Design of Existing Code — Martin Fowler   

Technical Agile Coaching with the Samman Method — Emily Bache
