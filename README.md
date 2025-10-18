
# Ejemplo 02 – CBV (CRUD completo)

Este proyecto implementa **Class-Based Views** con CRUD completo para `Libro`.

## Pasos rápidos

```bash
# 1) Crear y activar entorno
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 2) Instalar Django
pip install "Django>=5.0,<6.0"

# 3) Migraciones
python manage.py migrate

# 4) Crear superusuario (opcional)
python manage.py createsuperuser

# 5) Ejecutar
python manage.py runserver
```

Abrir: http://127.0.0.1:8000/ejemplo02/

## Estructura principal
- `app_libro` : Modelo `Libro(titulo, autor)` y admin.
- `app_ejemplo02` : Vistas **CBV** `ListView/DetailView/CreateView/UpdateView/DeleteView`.
- `templates/app_ejemplo02` : Plantillas `libro_list`, `libro_detail`, `libro_form`, `libro_confirm_delete`.
