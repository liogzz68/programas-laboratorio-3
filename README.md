# programas-laboratorio-3
import re

def validar_carnet(carnet):
    """
    Valida un carnet con formato: 2 letras seguidas de 6 números (ej. AB123456).
    """
    # Definimos el patrón: ^ indica inicio, [A-Z]{2} son 2 letras, \d{6} son 6 dígitos, $ es fin
    patron = r'^[A-Z]{2}\d{6}$'
    
    # Eliminamos espacios en blanco accidentales
    carnet = carnet.strip().upper()
    
    if not carnet:
        return False, "El campo del carnet no puede estar vacío."
    
    if re.match(patron, carnet):
        return True, f"El carnet {carnet} es válido."
    else:
        return False, "Formato inválido. Debe ser: 2 letras y 6 números (ej: AA000000)."

# --- Ejemplo de uso ---
entrada = input("Ingresa tu número de carnet: ")
es_valido, mensaje = validar_carnet(entrada)

if es_valido:
    print(f"✅ {mensaje}")
else:
    print(f"❌ Error: {mensaje}")
