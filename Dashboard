"""
Dashboard  - Programación Orientada a Objetos

Este archivo cumple dos propósitos:
1) Explorar las carpetas por unidad y ejecutar scripts del curso (lanzador).
2) Llevar un control de tareas/proyectos como estudiante (perfil + gestor de tareas).

Notas de adaptación (tarea):
- Se reorganizó el dashboard aplicando POO (clases, dataclasses).
- Se agregó persistencia local en JSON (sin dependencias externas).
- Se agregó exportación de un resumen a Markdown para evidencias.
"""

from __future__ import annotations

import json
import os
import subprocess
from dataclasses import asdict, dataclass
from datetime import datetime
from typing import Any, Optional


def limpiar_pantalla() -> None:
    """Limpia la pantalla de la terminal (Windows/Linux/macOS)."""
    os.system("cls" if os.name == "nt" else "clear")


def pedir_texto(mensaje: str, *, default: str = "") -> str:
    """Pide un texto; si viene vacío, devuelve el default."""
    valor = input(mensaje).strip()
    return valor if valor else default


def pedir_opcion(mensaje: str, opciones_validas: set[str]) -> str:
    """Pide una opción que pertenezca a un conjunto de válidas."""
    while True:
        valor = input(mensaje).strip()
        if valor in opciones_validas:
            return valor
        print("Opción no válida. Intenta de nuevo.")


def mostrar_codigo(ruta_script: str) -> Optional[str]:
    """Muestra el código fuente de un script y retorna su contenido."""
    ruta_script_absoluta = os.path.abspath(ruta_script)
    try:
        with open(ruta_script_absoluta, "r", encoding="utf-8") as archivo:
            codigo = archivo.read()
        print(f"\n--- Código de {ruta_script} ---\n")
        print(codigo)
        return codigo
    except FileNotFoundError:
        print("El archivo no se encontró.")
        return None
    except Exception as e:
        print(f"Ocurrió un error al leer el archivo: {e}")
        return None


def ejecutar_codigo(ruta_script: str) -> None:
    """Ejecuta el script en una nueva terminal (cuando sea posible)."""
    try:
        if os.name == "nt":  # Windows
            subprocess.Popen(["cmd", "/k", "python", ruta_script])
        else:  # Unix-based systems
            # xterm puede no existir en todos los entornos; por eso está en try/except.
            subprocess.Popen(["xterm", "-hold", "-e", "python3", ruta_script])
    except Exception as e:
        print(f"Ocurrió un error al ejecutar el código: {e}")


@dataclass
class PerfilEstudiante:
    nombre: str = "Domenica"
    matricula: str = ""
    grupo: str = ""
    repositorio_github: str = ""  # pega aquí el link de tu repo público


@dataclass
class Tarea:
    id: int
    titulo: str
    unidad: str = ""  # ejemplo: "Unidad 1"
    proyecto: str = ""  # ejemplo: "Herencia / Polimorfismo"
    fecha_entrega: str = ""  # ejemplo: "2026-02-15"
    estado: str = "pendiente"  # "pendiente" | "hecha"
    notas: str = ""
    creada_en: str = ""  # ISO datetime

    @staticmethod
    def nueva(id_tarea: int, titulo: str, **kwargs: Any) -> "Tarea":
        return Tarea(
            id=id_tarea,
            titulo=titulo,
            creada_en=datetime.now().isoformat(timespec="seconds"),
            **kwargs,
        )


class GestorTareas:
    """Gestor simple de tareas con persistencia local en JSON."""

    def __init__(self, ruta_json: str) -> None:
        self.ruta_json = ruta_json
        self.perfil = PerfilEstudiante()
        self.tareas: list[Tarea] = []
        self._cargar()

    def _cargar(self) -> None:
        if not os.path.exists(self.ruta_json):
            return
        try:
            with open(self.ruta_json, "r", encoding="utf-8") as f:
                data = json.load(f)
            self.perfil = PerfilEstudiante(**(data.get("perfil", {}) or {}))
            self.tareas = [Tarea(**t) for t in (data.get("tareas", []) or [])]
        except Exception as e:
            print(f"No se pudo cargar el archivo de datos: {e}")

    def guardar(self) -> None:
        data = {
            "perfil": asdict(self.perfil),
            "tareas": [asdict(t) for t in self.tareas],
        }
        with open(self.ruta_json, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False, indent=2)

    def siguiente_id(self) -> int:
        return (max((t.id for t in self.tareas), default=0) + 1) if self.tareas else 1

    def agregar(self, tarea: Tarea) -> None:
        self.tareas.append(tarea)
        self.guardar()

    def marcar_hecha(self, id_tarea: int) -> bool:
        for t in self.tareas:
            if t.id == id_tarea:
                t.estado = "hecha"
                self.guardar()
                return True
        return False

    def eliminar(self, id_tarea: int) -> bool:
        original = len(self.tareas)
        self.tareas = [t for t in self.tareas if t.id != id_tarea]
        if len(self.tareas) != original:
            self.guardar()
            return True
        return False

    def exportar_markdown(self, ruta_md: str) -> None:
        pendientes = [t for t in self.tareas if t.estado != "hecha"]
        hechas = [t for t in self.tareas if t.estado == "hecha"]

        def fila(t: Tarea) -> str:
            return (
                f"- [{ 'x' if t.estado == 'hecha' else ' ' }] "
                f"**#{t.id}** {t.titulo}"
                f"{' — ' + t.unidad if t.unidad else ''}"
                f"{' — ' + t.proyecto if t.proyecto else ''}"
                f"{' — entrega: ' + t.fecha_entrega if t.fecha_entrega else ''}"
            )

        contenido = [
            f"# Dashboard de Estudiante - {self.perfil.nombre}",
            "",
            "## Perfil",
            f"- **Matrícula**: {self.perfil.matricula or '(sin registrar)'}",
            f"- **Grupo**: {self.perfil.grupo or '(sin registrar)'}",
            f"- **Repositorio**: {self.perfil.repositorio_github or '(sin registrar)'}",
            "",
            f"Generado: {datetime.now().isoformat(timespec='seconds')}",
            "",
            "## Tareas pendientes",
            *(["- (sin tareas pendientes)"] if not pendientes else [fila(t) for t in pendientes]),
            "",
            "## Tareas completadas",
            *(["- (sin tareas completadas)"] if not hechas else [fila(t) for t in hechas]),
            "",
        ]

        with open(ruta_md, "w", encoding="utf-8") as f:
            f.write("\n".join(contenido))


class DashboardEstudiante:
    """Dashboard principal (menú) para estudiante."""

    def __init__(self) -> None:
        self.ruta_base = os.path.dirname(__file__)
        self.ruta_datos = os.path.join(self.ruta_base, ".dashboard_estudiante.json")
        self.gestor = GestorTareas(self.ruta_datos)

        # Puedes agregar más unidades aquí conforme avance el curso.
        self.unidades: dict[str, str] = {
            "1": "Unidad 1",
            "2": "Unidad 2",
        }

    # ----------------------------- Menú principal -----------------------------
    def ejecutar(self) -> None:
        while True:
            limpiar_pantalla()
            self._encabezado()
            print("1 - Explorar unidades y ejecutar scripts")
            print("2 - Gestor de tareas (agregar/listar/marcar/exportar)")
            print("3 - Perfil (ver/editar)")
            print("0 - Salir")

            op = pedir_opcion("\nElige una opción: ", {"1", "2", "3", "0"})
            if op == "0":
                print("Saliendo del programa.")
                return
            if op == "1":
                self.menu_unidades()
            elif op == "2":
                self.menu_tareas()
            elif op == "3":
                self.menu_perfil()

    def _encabezado(self) -> None:
        print("Dashboard - Estudiante (POO)")
        print(f"Alumno: {self.gestor.perfil.nombre}")
        print("-" * 40)

    # -------------------------- Lanzador de scripts ---------------------------
    def menu_unidades(self) -> None:
        while True:
            limpiar_pantalla()
            self._encabezado()
            print("Explorador de unidades")
            for key in self.unidades:
                print(f"{key} - {self.unidades[key]}")
            print("0 - Regresar")

            eleccion_unidad = pedir_opcion("\nElige una unidad o '0' para regresar: ", set(self.unidades.keys()) | {"0"})
            if eleccion_unidad == "0":
                return

            ruta_unidad = os.path.join(self.ruta_base, self.unidades[eleccion_unidad])
            if not os.path.isdir(ruta_unidad):
                input("No existe la carpeta de esa unidad. Enter para continuar...")
                continue

            self._menu_subcarpetas(ruta_unidad)

    def _menu_subcarpetas(self, ruta_unidad: str) -> None:
        sub_carpetas = [f.name for f in os.scandir(ruta_unidad) if f.is_dir()]
        sub_carpetas.sort()

        while True:
            limpiar_pantalla()
            self._encabezado()
            print(f"Subcarpetas en: {os.path.basename(ruta_unidad)}")

            if not sub_carpetas:
                input("No hay subcarpetas. Enter para regresar...")
                return

            for i, carpeta in enumerate(sub_carpetas, start=1):
                print(f"{i} - {carpeta}")
            print("0 - Regresar")

            eleccion = input("\nElige una subcarpeta o '0' para regresar: ").strip()
            if eleccion == "0":
                return
            try:
                idx = int(eleccion) - 1
                if 0 <= idx < len(sub_carpetas):
                    self._menu_scripts(os.path.join(ruta_unidad, sub_carpetas[idx]))
                else:
                    input("Opción no válida. Enter para continuar...")
            except ValueError:
                input("Opción no válida. Enter para continuar...")

    def _menu_scripts(self, ruta_sub_carpeta: str) -> None:
        scripts = [f.name for f in os.scandir(ruta_sub_carpeta) if f.is_file() and f.name.endswith(".py")]
        scripts.sort()

        while True:
            limpiar_pantalla()
            self._encabezado()
            print(f"Scripts en: {os.path.basename(ruta_sub_carpeta)}")

            if not scripts:
                input("No hay scripts .py aquí. Enter para regresar...")
                return

            for i, script in enumerate(scripts, start=1):
                print(f"{i} - {script}")
            print("0 - Regresar")
            print("9 - Menú principal")

            eleccion = input("\nElige un script ('0' regresar, '9' menú principal): ").strip()
            if eleccion == "0":
                return
            if eleccion == "9":
                return

            try:
                idx = int(eleccion) - 1
                if 0 <= idx < len(scripts):
                    ruta_script = os.path.join(ruta_sub_carpeta, scripts[idx])
                    codigo = mostrar_codigo(ruta_script)
                    if codigo is not None:
                        ejecutar = pedir_opcion("\n¿Deseas ejecutar el script? (1=Sí, 0=No): ", {"1", "0"})
                        if ejecutar == "1":
                            ejecutar_codigo(ruta_script)
                        input("\nEnter para volver al menú de scripts...")
                else:
                    input("Opción no válida. Enter para continuar...")
            except ValueError:
                input("Opción no válida. Enter para continuar...")

    # ---------------------------- Gestor de tareas ----------------------------
    def menu_tareas(self) -> None:
        while True:
            limpiar_pantalla()
            self._encabezado()
            print("Gestor de tareas")
            print("1 - Listar tareas")
            print("2 - Agregar tarea")
            print("3 - Marcar tarea como hecha")
            print("4 - Eliminar tarea")
            print("5 - Exportar resumen a Markdown (MI_DASHBOARD.md)")
            print("0 - Regresar")

            op = pedir_opcion("\nElige una opción: ", {"1", "2", "3", "4", "5", "0"})
            if op == "0":
                return
            if op == "1":
                self._listar_tareas()
            elif op == "2":
                self._agregar_tarea()
            elif op == "3":
                self._marcar_hecha()
            elif op == "4":
                self._eliminar_tarea()
            elif op == "5":
                ruta_md = os.path.join(self.ruta_base, "MI_DASHBOARD.md")
                self.gestor.exportar_markdown(ruta_md)
                input(f"Listo: se generó {ruta_md}\nEnter para continuar...")

    def _listar_tareas(self) -> None:
        limpiar_pantalla()
        self._encabezado()
        if not self.gestor.tareas:
            input("No tienes tareas registradas.\nEnter para continuar...")
            return

        print("Listado de tareas (pendientes primero)\n")
        ordenadas = sorted(self.gestor.tareas, key=lambda t: (t.estado == "hecha", t.id))
        for t in ordenadas:
            estado = "HECHA" if t.estado == "hecha" else "PENDIENTE"
            print(f"#{t.id} [{estado}] {t.titulo}")
            if t.unidad or t.proyecto or t.fecha_entrega:
                print(f"  - Unidad: {t.unidad or '-'} | Proyecto/tema: {t.proyecto or '-'} | Entrega: {t.fecha_entrega or '-'}")
            if t.notas:
                print(f"  - Notas: {t.notas}")
            if t.creada_en:
                print(f"  - Creada: {t.creada_en}")
            print()

        input("Enter para continuar...")

    def _agregar_tarea(self) -> None:
        limpiar_pantalla()
        self._encabezado()
        print("Agregar nueva tarea\n")

        titulo = pedir_texto("Título: ")
        if not titulo:
            input("El título es obligatorio. Enter para continuar...")
            return

        unidad = pedir_texto("Unidad (ej: Unidad 1): ")
        proyecto = pedir_texto("Proyecto/tema (ej: Herencia): ")
        fecha_entrega = pedir_texto("Fecha de entrega (YYYY-MM-DD): ")
        notas = pedir_texto("Notas (opcional): ")

        tarea = Tarea.nueva(
            self.gestor.siguiente_id(),
            titulo,
            unidad=unidad,
            proyecto=proyecto,
            fecha_entrega=fecha_entrega,
            notas=notas,
        )
        self.gestor.agregar(tarea)
        input(f"Tarea agregada con ID #{tarea.id}. Enter para continuar...")

    def _marcar_hecha(self) -> None:
        limpiar_pantalla()
        self._encabezado()
        print("Marcar tarea como hecha\n")
        try:
            id_tarea = int(pedir_texto("ID de la tarea: "))
        except ValueError:
            input("ID inválido. Enter para continuar...")
            return

        if self.gestor.marcar_hecha(id_tarea):
            input("Listo: tarea marcada como hecha. Enter para continuar...")
        else:
            input("No se encontró una tarea con ese ID. Enter para continuar...")

    def _eliminar_tarea(self) -> None:
        limpiar_pantalla()
        self._encabezado()
        print("Eliminar tarea\n")
        try:
            id_tarea = int(pedir_texto("ID de la tarea: "))
        except ValueError:
            input("ID inválido. Enter para continuar...")
            return

        confirmar = pedir_opcion("¿Seguro que deseas eliminarla? (1=Sí, 0=No): ", {"1", "0"})
        if confirmar != "1":
            return

        if self.gestor.eliminar(id_tarea):
            input("Tarea eliminada. Enter para continuar...")
        else:
            input("No se encontró una tarea con ese ID. Enter para continuar...")

    # ------------------------------- Perfil ----------------------------------
    def menu_perfil(self) -> None:
        while True:
            limpiar_pantalla()
            self._encabezado()
            p = self.gestor.perfil
            print("Perfil actual\n")
            print(f"1 - Nombre: {p.nombre}")
            print(f"2 - Matrícula: {p.matricula or '(vacío)'}")
            print(f"3 - Grupo: {p.grupo or '(vacío)'}")
            print(f"4 - Repositorio GitHub: {p.repositorio_github or '(vacío)'}")
            print("0 - Regresar")

            op = pedir_opcion("\n¿Qué deseas editar?: ", {"1", "2", "3", "4", "0"})
            if op == "0":
                return
            if op == "1":
                p.nombre = pedir_texto("Nuevo nombre: ", default=p.nombre)
            elif op == "2":
                p.matricula = pedir_texto("Nueva matrícula: ", default=p.matricula)
            elif op == "3":
                p.grupo = pedir_texto("Nuevo grupo: ", default=p.grupo)
            elif op == "4":
                p.repositorio_github = pedir_texto("Link del repo (público): ", default=p.repositorio_github)

            self.gestor.guardar()


# Ejecutar el dashboard (entrada principal)
if __name__ == "__main__":
    DashboardEstudiante().ejecutar()

