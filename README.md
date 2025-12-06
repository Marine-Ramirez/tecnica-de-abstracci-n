# tecnica-de-abstracci-n
Técnica de Abstracción 
class Auto:
    def encender(self):
        print("El auto está encendido.")

    def avanzar(self):
        print("El auto está avanzando.")

# El usuario NO necesita saber cómo funciona el motor internamente
auto = Auto()
auto.encender()
auto.avanzar()
