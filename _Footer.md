Enlace al modelo conceptual que contiene clases, atributos y  asociaciones y glosario de términos.
https://app.genmymodel.com/api/projects/_WhuBMPnMEe2JlLbgf0QSMg/diagrams/_WhuBM_nMEe2JlLbgf0QSMg/svg

# Clase Serie con atributos, tipo y relación: 

    imagen: string;
    nombre: string;
    Relación: (muchos * a muchos * ) con: personas: Persona[];
    Relación: (muchos * a muchos * ) con: categorias: Categoria[];
    Relación: (muchos * a muchos * ) con: plataformas: Plataforma[];
    Relación: (uno 1 a uno o muchos 1..*) con: episodios: Episodio[];

# Clase Persona con atributos, tipo y relación: 

    nombre: string;
    foto: string;
    descripcion: string;
    listado_series: string;
    rol: "Actor" | "Director"
    Relación: (muchos * a muchos * ) con: series: Serie[] 


# Clase Categoria con atributos, tipo y relación: 

    nombre: string;
    Relación: (muchos * a muchos * ) con: series: Serie[]


# Clase Plataforma con atributos, tipo y relación: 

    nombre: string;
    sitio_web: string;
    Relación: (muchos * a muchos * ) con: series: Serie[] 
    Relación: (uno 1 a muchos * ) con: planes: Plan[];


# Clase Plan con atributos y tipo:
    precio: number;
    Relación: de agregación - (muchos * a uno 1 ) con: Plataforma 
    


# Clase Episodio con atributos, tipo y relación: 

    nombre: string;
    resumen: string;
    duracion: number;
    Relación: de composición - (uno o muchos 1..* a uno 1 ) con: series: Serie[] 
