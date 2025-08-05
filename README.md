# Literalura
Tarea para entregar de literatura
se hizo varias paquetes
package com.gerchon.Literalura.dto;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;

@JsonIgnoreProperties(ignoreUnknown = true)
public class AutorDTO {
    @JsonProperty("name")
    private String nombre;

    @JsonProperty("birth_year")
    private int fechaNacimiento;

    @JsonProperty("death_year")
    private int fechaFallecimiento;

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public int getFechaNacimiento() {
        return fechaNacimiento;
    }

    public void setFechaNacimiento(int fechaNacimiento) {
        this.fechaNacimiento = fechaNacimiento;
    }

    public int getFechaFallecimiento() {
        return fechaFallecimiento;
    }

    public void setFechaFallecimiento(int fechaFallecimiento) {
        this.fechaFallecimiento = fechaFallecimiento;
        package com.gerchon.Literalura.dto;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;

import java.util.List;

@JsonIgnoreProperties(ignoreUnknown = true)
public class LibroDTO {

    @JsonProperty("id")
    private int id;

    @JsonProperty("title")
    private String titulo;

    @JsonProperty("authors")
    private List<AutorDTO> autores;

    @JsonProperty("languages")
    private List<String> idiomas;

    @JsonProperty("download_count")
    private int numeroDescargas;

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getTitulo() {
        return titulo;
    }

    public void setTitulo(String titulo) {
        this.titulo = titulo;
    }

    public List<AutorDTO> getAutores() {
        return autores;
    }

    public void setAutores(List<AutorDTO> autores) {
        this.autores = autores;
    }

    public List<String> getIdiomas() {
        return idiomas;
    }

    public void setIdiomas(List<String> idiomas) {
        this.idiomas = idiomas;
    }

    public int getNumeroDescargas() {
        return numeroDescargas;
    }

    public void setNumeroDescargas(int numeroDescargas) {
        this.numeroDescargas = numeroDescargas;
    }
}
package com.gerchon.Literalura.dto;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;

import java.util.List;

@JsonIgnoreProperties(ignoreUnknown = true)
public class RespuestaLibrosDTO {
    @JsonProperty("results")
    private List<LibroDTO> libros;

    public List<LibroDTO> getLibros() {
        return libros;
    }

    public void setLibros(List<LibroDTO> libros){
        this.libros = libros;
    }
}
Dentro de cada paquete se fue generando las clases
package com.gerchon.Literalura.model;


import jakarta.persistence.*;

import java.util.List;

@Entity
@Table(name = "autores")
public class Autor {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    private int fechaNacimiento;
    private Integer fechaFallecimiento;

    @OneToMany(mappedBy = "autor", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Libro> libros;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public int getFechaNacimiento() {
        return fechaNacimiento;
    }

    public void setFechaNacimiento(int fechaNacimiento) {
        this.fechaNacimiento = fechaNacimiento;
    }

    public Integer getFechaFallecimiento() {
        return fechaFallecimiento;
    }

    public void setFechaFallecimiento(Integer fechaFallecimiento) {
        this.fechaFallecimiento = fechaFallecimiento;
    }

    public List<Libro> getLibros() {
        return libros;
    }

    public void setLibros(List<Libro> libros) {
        this.libros = libros;
    }

    @Override
    public String toString() {
        return "Autor{" +
                "id=" + id +
                ", nombre='" + nombre + '\'' +
                ", fechaNacimiento=" + fechaNacimiento +
                ", fechaFallecimiento=" + fechaFallecimiento +
                ", libros=" + libros +
                '}';
    }
}

package com.gerchon.Literalura.model;

import jakarta.persistence.*;

@Entity
@Table(name = "libros")
public class Libro {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;
    private String titulo;
    private String idioma;
    private int numeroDescargas;

    @ManyToOne
    @JoinColumn(name = "autor_id")
    private Autor autor;

    public long getId() {
        return id;
    }

    public void setId(long id) {
        this.id = id;
    }

    public String getTitulo() {
        return titulo;
    }

    public void setTitulo(String titulo) {
        this.titulo = titulo;
    }

    public int getNumeroDescargas() {
        return numeroDescargas;
    }

    public void setNumeroDescargas(int numeroDescargas) {
        this.numeroDescargas = numeroDescargas;
    }

    public String getIdioma() {
        return idioma;
    }

    public void setIdioma(String idioma) {
        this.idioma = idioma;
    }

    public Autor getAutor() {
        return autor;
    }

    public void setAutor(Autor autor) {
        this.autor = autor;
    }

    @Override
    public String toString() {
        return "Libro{" +
                "id=" + id +
                ", titulo='" + titulo + '\'' +
                ", idioma='" + idioma + '\'' +
                ", numeroDescargas=" + numeroDescargas +
                ", autor=" + autor +
                '}';
    }
}

    }
}
package com.gerchon.Literalura.principal;

import com.gerchon.Literalura.dto.AutorDTO;
import com.gerchon.Literalura.dto.LibroDTO;
import com.gerchon.Literalura.dto.RespuestaLibrosDTO;
import com.gerchon.Literalura.model.Autor;
import com.gerchon.Literalura.model.Libro;
import com.gerchon.Literalura.service.AutorService;
import com.gerchon.Literalura.service.ConsumoAPI;
import com.gerchon.Literalura.service.ConvierteDatos;
import com.gerchon.Literalura.service.LibroService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.util.List;
import java.util.Optional;
import java.util.Scanner;
import java.util.stream.Collectors;

@Component
public class Principal {
    @Autowired
    private LibroService libroService;

    @Autowired
    private AutorService autorService;

    @Autowired
    private ConsumoAPI consumoAPI;

    @Autowired
    private ConvierteDatos convierteDatos;

    private static final String BASE_URL = "https://gutendex.com/books/";

    public void mostrarMenu() {
        Scanner scanner = new Scanner(System.in);
        int opcion;
        do {
            System.out.println("--- LITERALURA ---");
            System.out.println("1 - Buscar libro por titulo");
            System.out.println("2 - Listar libros registrados");
            System.out.println("3 - Listar autores registrados");
            System.out.println("4 - Listar autores vivos en un año");
            System.out.println("5 - Listar libros por idioma");
            System.out.println("0 - Salir");
            System.out.println("Seleccione una opcion: ");
            opcion = scanner.nextInt();
            scanner.nextLine();

            switch (opcion) {
                case 1:
                    System.out.println("Ingrese el titulo del libro: ");
                    String titulo = scanner.nextLine();
                    try {
                        String encodedTitulo = URLEncoder.encode(titulo, StandardCharsets.UTF_8);
                        String json = consumoAPI.obtenerdatos(BASE_URL + "?search=" + encodedTitulo);
                        RespuestaLibrosDTO respuestaLibrosDTO = convierteDatos.obtenerDatos(json, RespuestaLibrosDTO.class);
                        List<LibroDTO> librosDTO = respuestaLibrosDTO.getLibros();
                        boolean libroRegistrado = false;
                        if (librosDTO.isEmpty()) {
                            System.out.println("Libro no encontrado en la API");
                        } else {
                            libroRegistrado = false;
                            for (LibroDTO libroDTO : librosDTO) {
                                if (libroDTO.getTitulo().equalsIgnoreCase(titulo)) {
                                    Optional<Libro> libroExistente = libroService.obtenerLibrosPorTitulo(titulo);
                                    if (libroExistente.isPresent()) {
                                        System.out.println("Detalle: Clave (titulo)=(" + titulo + ") ya existe);
                                        System.out.println("No se puede registrar el mismo libro");
                                        libroRegistrado = true;
                                        break;
                                    } else {
                                        Libro libro = new Libro();
                                        libro.setTitulo(libroDTO.getTitulo());
                                        libro.setIdioma(libroDTO.getIdiomas().get(0));
                                        libro.setNumeroDescargas(libroDTO.getNumeroDescargas());

                                        AutorDTO primerAutorDTO = libroDTO.getAutores().get(0);
                                        Autor autor = autorService.obtenerAutorPorNombre(primerAutorDTO.getNombre())
                                                .orElseGet(() -> {
                                                    Autor nuevoAutor = new Autor();
                                                    nuevoAutor.setNombre(primerAutorDTO.getNombre());
                                                    nuevoAutor.setFechaNacimiento(primerAutorDTO.getFechaNacimiento());
                                                    nuevoAutor.setFechaFallecimiento(primerAutorDTO.getFechaFallecimiento());
                                                    return autorService.crearAutor(nuevoAutor);
                                                });
                                    }
                                    Libro libro;
                                    Autor autor;
                                    libro.setAutor(autor);
                                    libroService.crearLibro(libro);
                                    System.out.println("Libro registrado: " + libro.getTitulo());
                                    mostrarDetallesLibro(libroDTO);
                                    libroRegistrado = true;
                                    break;
                                }
                            }
                        }
                        if (!libroRegistrado) {
                            System.out.println("No se encontró un libro exactamente con el titulo´" + titulo +"´);
                        }
                    }
            }        catch (Exception e) {
                        System.out.println("Error al obtener datos de la API: " + e.getMessage());
            }
                     break;
                case 2:
                      libroService.listarLibros().forEach( libro -> {
                          System.out.println("------LIBRO-------");
                          System.out.println("Titulo: " + libro.getTitulo());
                          System.out.println("Autor: " + (libro.getAutor() != null ? libro.getAutor()));
                          System.out.println("Idioma: " + libro.getIdioma());
                          System.out.println("Numero de descargas: " + libro.getNumeroDescargas());
                      });
                       break;
                case 3:
                     autorService.listarAutores().forEach( autor -> {
                        System.out.println("------AUTOR-------");
                        System.out.println("Autor: " + autor.getNombre());
                        System.out.println("Fecha de nacimiento:" + autor.getFechaNacimiento());
                        System.out.println("Fecha de fallecimiento: " + (autor.getFechaFallecimiento()));
                        String libros = autor.getLibros().stream()
                                .map(Libro::getTitulo)
                                .collect(Collectors.joining(", "));
                         System.out.println("Libros: [" + libros + "]");

                     });
                     break;
                case 4:
                    System.out.println("Ingrese el año vivo del autor que busca");
                    int fecha = scanner.nextInt();
                    scanner.nextLine();
                    List<Autor> autoresVivos = autorService.listarAutoresVivosEnFecha(fecha);
                    if (autoresVivos.isEmpty()) {
                        System.out.println("No se encontraron autores vivos en el año" + fecha);
                    } else {
                        autoresVivos.forEach( autor -> {
                            System.out.println("------AUTOR-------");
                            System.out.println("Autor: " + autor.getNombre());
                            System.out.println("Fecha de nacimiento:" + autor.getFechaNacimiento());
                            System.out.println("Fecha de fallecimiento: " + (autor.getFechaFallecimiento()));
                            System.out.println("Libros: " + autor.getLibros().size());

                        });
                    }
                    break;
                case 5:
                    System.out.println("Ingrese el idioma:");
                    System.out.println("es");
                    System.out.println("en");
                    System.out.println("fr");
                    System.out.println("pt");
                    String idioma = scanner.nextLine();
                    if ("es".equalsIgnoreCase(idioma)) || "en".equalsIgnoreCase(idioma) || "fr".equalsIgnoreCase(idioma) || "pt".equalsIgnoreCase(idioma)
                        libroService.listarLibrosPorIdioma(idioma).forEach(libro -> {
                            System.out.println("------LIBRO-------");
                            System.out.println("Titulo: " + libro.getTitulo());
                            System.out.println("Autor: " + (libro.getAutor() != null ? libro.getAutor()));
                            System.out.println("Idioma: " + libro.getIdioma());
                            System.out.println("Numero de descargas: " + libro.getNumeroDescargas());

                        });
                    } else {
                        System.out.println("idioma no válido, intente de nuevo");

                    } break;
                case 0:
                    System.out.println("Saliendo");
                    break;
                default:
                     System.out.println("opción no valida, intente de nuevo");
            }
        } while (opcion != 0)
        scanner.close();
    }
    private void  mostrarDetallesLibro(LibroDTO libroDTO) {
        System.out.println("-------LIBRO------");
        System.out.println("Titulo: " + libroDTO.getTitulo());
        System.out.println("Autor: " + (libroDTO.getAutores().isEmpty() ? "Desconocido" : libroDTO.getAutores()));
        System.out.println("Idioma: " + libroDTO.getIdiomas().get(0));
        System.out.println("Numero de descargas: "+ libroDTO.getNumeroDescargas());
    }


}
package com.gerchon.Literalura.repository;

import com.gerchon.Literalura.model.Autor;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;
import java.util.Optional;

public interface AutorRepository extends JpaRepository<Autor, Long> {
    Optional<Autor> findByNombre(String nombre);
    @Query("SELECT a FROM Autor a lEFT JOIN FETCH a.libros WHERE (a.fechaFallecimiento IS NULL OR a.fechaFallecimiento > : fecha) AND a.fechaNacimiento <= :fecha")
    List<Autor> findAutoresVivosEnFechaConLibros(@Param("fecha") int fecha);

    @Query("SELECT a FROM Autor a lEFT JOIN FETCH a.libros")
    List<Autor> findAllConLibros();

package com.gerchon.Literalura.repository;


import com.gerchon.Literalura.model.Libro;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

public interface LibroRepository extends JpaRepository<Libro, long> {
    
    Optional<Libro> findByTituloIgnoreCase(String titulo);
    @Query("SELECT l FROM libro WHERE l.idioma = :idioma")

    List<Libro> findByIdioma(String idioma);
}
package com.gerchon.Literalura.service;

import com.gerchon.Literalura.model.Autor;
import com.gerchon.Literalura.repository.AutorRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public class AutorService {

    @Autowired
    private AutorRepository autorRepository;

    public List<Autor> listarAutores(){
        return autorRepository.findAllConLibros();
    }
    public List<Autor> listarAutoresVivosEnFecha(int fecha){
        return autorRepository.findAutoresVivosEnFechaConLibros(fecha);
    }

    public Autor crearAutor(Autor autor){
        return autorRepository.save(autor);
    }

    public Optional<Autor> obtenerAutorPorId(Long id) {
        return autorRepository.findById(id);
    }
    public Optional<Autor> obtenerAutorPorNombre(String nombre){
        return autorRepository.findByNombre(nombre);
    }
    public Autor actualizarAutor(Long id, Autor autorDetalles){
        Autor autor = autorRepository.findById(id).orElseThrow(() -> new RuntimeException("Autor no Encontrado"));
        autor.setNombre(autorDetalles.getNombre());
        autor.setFechaNacimiento(autorDetalles.getFechaNacimiento());
        autor.setFechaFallecimiento(autorDetalles.getFechaFallecimiento());
        return autorRepository.save(autor);
    }
    public void eliminarAutor(Long id) {
        autorRepository.deleteById(id);
    }
    package com.gerchon.Literalura.service;

import org.springframework.stereotype.Component;

import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

@Component
public class ConsumoAPI {

    public String obtenerdatos(String url){
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(url))
                .build();
        HttpResponse<String> response = null


        try {
            response = client.send(request, HttpResponse.BodyHandlers.ofString());
        } catch (IOException e) {
            throw new RuntimeException("Error de E/S al obtener datos de la API", e);
        } catch (InterruptedException e) {
            throw new RuntimeException("La solicitud fue interrumpida", e);
        }

        String json = response.body();
        return json;

    }
}
package com.gerchon.Literalura.service;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.stereotype.Component;

@Component
public class ConvierteDatos implements IConvierteDatos{
    private ObjectMapper objectMapper = ObjectMapper();

    @Override
    public <T, clase> T obtenerDatos(String json, class<T> clase){
        try {
            return objectMapper.readValue(json, clase);
        } catch (JsonProcessingException e){
            throw  new RuntimeException("Error al deserializar el JSON", e)
        }
    }
}


public interface IConvierteDatos {
    <T> T obtenerDatos(String Json, Class<T> clase);
}

package com.gerchon.Literalura.service;


import com.gerchon.Literalura.model.Libro;
import com.gerchon.Literalura.repository.LibroRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public class LibroService {

    @Autowired
    private LibroRepository libroRepository;

    public List<Libro> listarLibros(){
        return libroRepository.findAll();
    }
    public List<Libro> listarLibrosPorIdioma(String idioma){
        return  libroRepository.findByIdioma(idioma);
    }
    public Libro crearLibro(Libro libro){
        return libroRepository.save(libro);
    }
    public Optional<Libro> obtenerLibroPorId(Long id){
        return libroRepository.findById(id);
    }
    public Optional<Libro> obtenerLibrosPorTitulo(String titulo){
        return libroRepository.findByTituloIgnoreCase(titulo);
    }

    public Libro actualizarLibro(Long id, Libro libroDetalles){
        Libro libro = libroRepository.findById(id).orElseThrow(() -> new RuntimeException("Libro no encontrado"));
        libro.setTitulo(libroDetalles.getTitulo());
        libro.setIdioma(libroDetalles.getIdioma());
        libro.setNumeroDescargas(libroDetalles.getNumeroDescargas());
        libro.setAutor(libroDetalles.getAutor());
        return libroRepository.save(libro);

    }
    public void eliminarLibro(Long id){
        libroRepository.deleteById(id);
    }
}
package com.gerchon.Literalura;

import com.gerchon.Literalura.principal.Principal;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class LiteraluraApplication implements CommandLineRunner {

	@Autowired
	private final Principal principal;

    public LiteraluraApplication(Principal principal) {
        this.principal = principal;
    }

    public static void main(String[] args) {
		SpringApplication.run(LiteraluraApplication.class, args);
	}

	@Override
	public void run(String... args) throws Exception {
		principal.mostrarMenu();
	}
}


