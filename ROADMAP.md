# Roadmap

Reglas y contenidos propuestos que **todavía no forman parte de la guía**. Al
incorporarse al [README](README.md) se quitan de acá y se registran en el
[CHANGELOG](CHANGELOG.md).

Estos ítems vienen de la "Whishlist" del viejo `changelog.txt`. Están tal como fueron
anotados: son apuntes, no reglas redactadas. Antes de incorporar cualquiera de ellos
hay que darle la forma del resto de la guía (número de regla, ancla, motivo y ejemplos
de *mal* / *bien*).

## Reglas propuestas

### Chequear las variables antes de un `for each`

Mejora la performance evitando recorrer la tabla cuando ya se sabe que no hay nada
que buscar.

```javascript
if not &TeamId.IsEmpty()
	for each Team
		&OrganizationId = OrganizationId
	endfor
endif
```

### Usar `FromString` al leer un booleano desde un string

Devuelve `True` tanto para `1` como para `TRUE`.

### Convención de nombres pendiente

La guía ya cubre el sufijo por acción en la regla 1.5 (`ClienteUpsert`), pero estos
casos no están contemplados:

- TextBlock: `Text[Nombre]`
- SDT: `[Nombre]SDT`
- Procedimiento que inserta un registro en una tabla: `[Nombre]Insert`
- Procedimiento que inserta o actualiza un registro en una tabla: `[Nombre]Upsert`

### No usar nombres de clase directamente

Utilizar un prefijo para poder referenciar dónde se usa la clase: `ThemeClass:EditForm`.

### Procedimiento para obtener un parámetro

- Al resolverlo por referencias se puede ver quién lo usa.
- Darle un valor por defecto o inicializarlo si es necesario.
- Utilizar un dominio de parámetros.

## Secciones propuestas

- **Glosario.**
- **Patrón — Sobrecarga en GeneXus.**

## Inconsistencias detectadas en la guía

Contenido ya publicado que conviene resolver:

- **Los enlaces al wiki de GeneXus ya no llevan a la página citada.** Las direcciones
  `wiki.genexus.com/commwiki/servlet/wiki?...` (reglas 1.6, 1.7, 2.3, 5.1, 7.2, 7.3 y 7.4,
  y la sección Recursos) hoy redirigen a la portada de `docs.genexus.com`. Hay que
  reemplazarlas por la dirección actual de cada página, en los dos idiomas.
