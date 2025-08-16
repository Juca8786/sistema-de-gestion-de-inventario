# ===============================
# Sistema de Gestión de Inventarios
# Autor: [Tu Nombre]
# Fecha: [Coloca la fecha de entrega]
# Descripción:
# Este programa implementa un sistema simple de gestión de inventarios
# utilizando Programación Orientada a Objetos (POO) en Python.
# El sistema permite añadir, eliminar, actualizar, buscar y mostrar productos
# en el inventario a través de un menú en consola.
# ===============================

# -------------------------------
# Clase Producto
# -------------------------------
class Producto:
    def __init__(self, id_producto, nombre, cantidad, precio):
        """Constructor de la clase Producto"""
        self.id_producto = id_producto
        self.nombre = nombre
        self.cantidad = cantidad
        self.precio = precio

    # Métodos getters y setters
    def get_id(self):
        return self.id_producto

    def get_nombre(self):
        return self.nombre

    def set_nombre(self, nombre):
        self.nombre = nombre

    def get_cantidad(self):
        return self.cantidad

    def set_cantidad(self, cantidad):
        self.cantidad = cantidad

    def get_precio(self):
        return self.precio

    def set_precio(self, precio):
        self.precio = precio

    def __str__(self):
        """Representación en texto de un producto"""
        return f"ID: {self.id_producto} | Nombre: {self.nombre} | Cantidad: {self.cantidad} | Precio: ${self.precio:.2f}"


# -------------------------------
# Clase Inventario
# -------------------------------
class Inventario:
    def __init__(self):
        """El inventario se almacena como una lista de objetos Producto"""
        self.productos = []

    def añadir_producto(self, producto):
        """Añadir un nuevo producto asegurando que el ID sea único"""
        for p in self.productos:
            if p.get_id() == producto.get_id():
                print("⚠️ Error: Ya existe un producto con ese ID.")
                return
        self.productos.append(producto)
        print("✅ Producto añadido exitosamente.")

    def eliminar_producto(self, id_producto):
        """Eliminar producto por su ID"""
        for p in self.productos:
            if p.get_id() == id_producto:
                self.productos.remove(p)
                print("✅ Producto eliminado.")
                return
        print("⚠️ No se encontró un producto con ese ID.")

    def actualizar_producto(self, id_producto, cantidad=None, precio=None):
        """Actualizar cantidad o precio de un producto por ID"""
        for p in self.productos:
            if p.get_id() == id_producto:
                if cantidad is not None:
                    p.set_cantidad(cantidad)
                if precio is not None:
                    p.set_precio(precio)
                print("✅ Producto actualizado.")
                return
        print("⚠️ Producto no encontrado.")

    def buscar_producto(self, nombre):
        """Buscar producto(s) por nombre (pueden ser similares)"""
        resultados = [p for p in self.productos if nombre.lower() in p.get_nombre().lower()]
        if resultados:
            print("🔎 Resultados de la búsqueda:")
            for p in resultados:
                print(p)
        else:
            print("⚠️ No se encontraron productos con ese nombre.")

    def mostrar_todos(self):
        """Mostrar todos los productos del inventario"""
        if not self.productos:
            print("⚠️ El inventario está vacío.")
        else:
            print("📦 Productos en inventario:")
            for p in self.productos:
                print(p)


# -------------------------------
# Menú de Usuario en Consola
# -------------------------------
def menu():
    inventario = Inventario()

    while True:
        print("\n===== MENÚ DE INVENTARIO =====")
        print("1. Añadir producto")
        print("2. Eliminar producto")
        print("3. Actualizar producto")
        print("4. Buscar producto por nombre")
        print("5. Mostrar todos los productos")
        print("6. Salir")
        opcion = input("Selecciona una opción: ")

        if opcion == "1":
            id_producto = input("Ingrese el ID del producto: ")
            nombre = input("Ingrese el nombre del producto: ")
            cantidad = int(input("Ingrese la cantidad: "))
            precio = float(input("Ingrese el precio: "))
            producto = Producto(id_producto, nombre, cantidad, precio)
            inventario.añadir_producto(producto)

        elif opcion == "2":
            id_producto = input("Ingrese el ID del producto a eliminar: ")
            inventario.eliminar_producto(id_producto)

        elif opcion == "3":
            id_producto = input("Ingrese el ID del producto a actualizar: ")
            cantidad = input("Nueva cantidad (dejar en blanco si no se modifica): ")
            precio = input("Nuevo precio (dejar en blanco si no se modifica): ")

            cantidad = int(cantidad) if cantidad else None
            precio = float(precio) if precio else None
            inventario.actualizar_producto(id_producto, cantidad, precio)

        elif opcion == "4":
            nombre = input("Ingrese el nombre del producto a buscar: ")
            inventario.buscar_producto(nombre)

        elif opcion == "5":
            inventario.mostrar_todos()

        elif opcion == "6":
            print("👋 Saliendo del sistema de inventario. ¡Hasta luego!")
            break
        else:
            print("⚠️ Opción inválida, intente de nuevo.")


# -------------------------------
# Punto de entrada del programa
# -------------------------------
if __name__ == "__main__":
    menu()
