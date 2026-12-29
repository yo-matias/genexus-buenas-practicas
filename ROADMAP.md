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

### Indicar la transacción base en los `for each`

*Sección sugerida: Comandos y funciones.*

GeneXus deduce la tabla base de un `for each` a partir de los atributos que se usan
adentro. Si alguien agrega un atributo, la navegación puede cambiar sin que nadie lo
note. Con la transacción base explícita la tabla queda fija y el código dice qué recorre.
Los ejemplos de las reglas 7.3 y 7.4 ya la usan.

```javascript
// mal
for each
	where DocTipo = DocumentoTipos.Venta

	&Total = &Total + DocTot
endfor

// bien
for each Documento
	where DocTipo = DocumentoTipos.Venta

	&Total = &Total + DocTot
endfor
```

### Revisar el reporte de navegación

*Sección sugerida: Buenas prácticas.*

Antes de dar por terminado un `for each` sobre una tabla grande, revisar el reporte de
navegación del objeto. Si indica que se recorre la tabla entera, sin un índice que acote
el inicio y el fin, conviene revisar los filtros o crear el índice. Es la forma más
barata de detectar consultas lentas antes de que lleguen a producción.

### Controlar el resultado de un Business Component

*Sección sugerida: Buenas prácticas.*

`Save()` no avisa si falló. Sin revisar `Success()`, un error de validación pasa en
silencio y el `commit` confirma lo que sí se haya grabado en la misma unidad de trabajo.

```javascript
// &Cliente es un Business Component de la transacción Cliente
// &Mensajes es de tipo Messages

// mal
&Cliente.Load( &CliId)
&Cliente.CliNom = &CliNom
&Cliente.Save()
commit

// bien
&Cliente.Load( &CliId)
&Cliente.CliNom = &CliNom
&Cliente.Save()

if &Cliente.Success()
	commit
else
	rollback
	&Mensajes = &Cliente.GetMessages()
	// Registrar o devolver &Mensajes al llamador
endif
```

### Validar la respuesta de `HttpClient`

*Sección sugerida: Buenas prácticas.*

`Execute()` no falla si el servidor no responde o responde con error: hay que mirar
`ErrCode` (errores de comunicación) y `StatusCode` (respuesta del servidor) antes de
usar el contenido. Fijar también un `Timeout` acorde al servicio.

```javascript
// mal
&HttpClient.Execute( !'GET', &Url)
&Respuesta = &HttpClient.ToString()

// bien
&HttpClient.Timeout = 30
&HttpClient.Execute( !'GET', &Url)

do case
	case &HttpClient.ErrCode <> 0
		// Error de comunicación: registrar &HttpClient.ErrDescription

	case &HttpClient.StatusCode = 200
		&Respuesta = &HttpClient.ToString()

	otherwise
		// El servidor respondió con error: registrar &HttpClient.StatusCode
endcase
```

### No guardar secretos en el código ni en los logs

*Sección sugerida: Buenas prácticas, como ampliación de la regla 10.4.*

Una clave de API, un token o una contraseña escritos en el código quedan en la KB, en
cada copia exportada y en el historial de versiones. Deben leerse de la configuración
del ambiente o de un parámetro protegido (ver "Procedimiento para obtener un parámetro").
Por el mismo motivo que la regla 10.4, tampoco se registran en logs los encabezados
`Authorization`, los tokens ni datos personales de los usuarios.

```javascript
// mal
&HttpClient.AddHeader( !'Authorization', !'Bearer eyJhbGciOiJIUzI1NiJ9...')

// bien
&Token = ApiTokenGet()
&HttpClient.AddHeader( !'Authorization', format( !'Bearer %1', &Token))
```

### No dejar código comentado

*Sección sugerida: Comentarios.*

El historial de versiones del objeto (o GeneXus Server) ya guarda el código anterior.
Un bloque comentado obliga a cada lector a preguntarse si sigue vigente y, con el
tiempo, deja de compilar contra el modelo actual.

```javascript
// mal
// &Descuento = &Total * 0.1
// if &Descuento > 100
//    &Descuento = 100
// endif
&Descuento = DescuentoCalcular( &Total)

// bien
&Descuento = DescuentoCalcular( &Total)
```

## Secciones propuestas

- **Glosario.**
- **Patrón — Sobrecarga en GeneXus.**

## Inconsistencias detectadas en la guía

Contenido ya publicado que conviene resolver:

- **Los enlaces al wiki de GeneXus ya no llevan a la página citada.** Las direcciones
  `wiki.genexus.com/commwiki/servlet/wiki?...` (reglas 1.6, 1.7, 2.3, 5.1, 7.2, 7.3 y 7.4,
  y la sección Recursos) hoy redirigen a la portada de `docs.genexus.com`. Hay que
  reemplazarlas por la dirección actual de cada página, en los dos idiomas.
