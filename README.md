# targetasDePerfil.py
Creamos una interfaz gráfica con perfiles, información y botones para interactiar

Proyecto Flet: Componentes Personalizados (Unidad 2)
Este repositorio contiene un ejemplo práctico sobre la creación y uso de componentes definidos por el usuario utilizando el framework Flet (Python). El objetivo es demostrar cómo encapsular lógica y diseño en clases reutilizables.

🚀 Características
Encapsulamiento: Uso de clases que heredan de ft.Container para crear elementos de interfaz modulares.

Personalización: Propiedades dinámicas como nombre, rol y colores de borde.

Interactividad: Métodos internos para manejar eventos (clics de botones).

Layout Adaptable: Uso de ft.Column y ft.Row para organizar la información.

💻 Estructura del Código
El componente principal es TarjetaPerfil, el cual organiza la información de la siguiente manera:

Nombre: Texto en negrita tamaño 20.

Rol: Texto en estilo cursiva.

Acción: Botón elevado que imprime un saludo en la consola al ser presionado.

<img width="1882" height="333" alt="image" src="https://github.com/user-attachments/assets/d932ae12-257e-42c9-b3ca-277b7570bcbe" />

'''
import flet as ft

# Definición del componente personalizado (Subtema 2.3)
class TarjetaPerfil(ft.Container):
    def __init__(self, nombre, rol, color_borde=ft.Colors.BLUE):
        super().__init__()
        self.content = ft.Column(
            controls=[
                ft.Text(nombre, weight=ft.FontWeight.BOLD, size=20),
                ft.Text(rol, italic=True),
                ft.ElevatedButton("Ver Perfil", on_click=self.saludar)
            ],
            tight=True
        )
        self.border = ft.border.all(2, color_borde)
        self.padding = 10
        self.border_radius = 10
        self.width = 200

    def saludar(self, e):
        print(f"Interactuando con el componente de {self.content.controls[0].value}")

def main(page: ft.Page):
    page.title = "Unidad 2: Componentes Definidos por el Usuario"
    page.horizontal_alignment = ft.CrossAxisAlignment.CENTER

    # Instanciando nuestros componentes personalizados
    usuario1 = TarjetaPerfil("Ana García", "Desarrolladora Senior", ft.Colors.GREEN)
    usuario2 = TarjetaPerfil("Carlos Ruiz", "Arquitecto de Software")

    page.add(
        ft.Text("Lista de Usuarios", size=30, weight="bold"),
        ft.Row([usuario1, usuario2], alignment=ft.MainAxisAlignment.CENTER)
    )

ft.app(target=main)
'''
