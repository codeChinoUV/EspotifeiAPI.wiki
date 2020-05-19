# Nomenclatura
| Simbolo | Significado |
| -- | -- |
| X | El metodo no requiere autenticación |
| * | El metodo requiere autenticación |

## Login
| End Point | GET | POST | PUT | DELETE |
| -- | -- | -- | -- | -- |
| /v1/login | X | | | | 

## Usuarios
| End Point | GET | POST | PUT | DELETE |
| -- | --| -- | -- | -- |
| /v1/usuarios | * | X | * | |

## Generos
| End Point | GET | POST | PUT | DELETE |
| -- | --| -- | -- | -- |
| /v1/generos | X | | | |

## Disqueras
| End Point | GET | POST | PUT | DELETE |
| -- | --| -- | -- | -- |
| /v1/disqueras | | * | | |
| /v1/disqueras/<int: id_disquera> | X | | * | |
| /v1/disqueras/buscar/<string: cadena_busqueda> | X | | | |
 
## Creadores de contenido
| End Point | GET | POST | PUT | DELETE |
| -- | --| -- | -- | -- |

