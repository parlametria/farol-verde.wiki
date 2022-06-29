# Farol Verde

O projeto Farol Verde pretende disponibilizar aos eleitores brasileiros informações relevantes sobre o posicionamento dos candidatos ao parlamento à eleição de 2022 com relação às questões socioambientais. Para tal, se pretende desenvolver um portal web que permita aos eleitores identificar e buscar os candidatos que apoiam a causa, filtrando por localidade, idade, gênero e outras categorias que poderão ser incluídas na plataforma.


## Desenho e arquitetura

--- Principais funcionalidades

O foco é a página de candidato

![Screenshot from 2022-05-26 11-20-40](https://user-images.githubusercontent.com/2107018/170509544-6c989b50-70f2-4304-b7e8-36099bcc0381.png)

Board do [Miro](https://miro.com/app/board/uXjVOx1Poh0=/)

### Fluxograma do usuário

Pensando no eleitor como principal operador do sistema, temos inicialmente o seguinte macrofluxo de uso da plataforma:

```mermaid
gantt
    title Farol Verde
    dateFormat  YYYY-MM-DD
    excludes    weekends
    section Landing Page
      Desenvolver Langding Page   :done,a1, 2022-06-20, 6d
      Tratamento de Erros         :active, a2, after a1, 2d
      Modal de Confirmação        :a3, after a2, 2d
      Página de Termos            :a4, after a3, 1d
      Ajustes de Layout           :a5, after a4, 2d
    section Designer
      Desenvolver wireframes          :active, b1, 2022-06-20, 10d
      Ajustes de Layout Landing       :active, b2, after a1, 2d
      Reuniões de Alinhamento         :b3, after b2, 10d
      Elaboração de Layouts Finais    :b4, after b1, 15d 
    section Desenvolvimento
      Pag Parlametria       :c01, after b1 , 5d
      Pag Redes Sociais     :c02, after c01, 5d
      Pag Enquetes          :c03, after c02, 3d
      Pag Resp Enquetes     :c04, after c03, 4d
      Pag Candidato         :c05, after c04, 5d
      Pag Blog              :c06, after c05, 4d
      Pag do Blog           :c07, after c06, 4d
      Pag Candidatos        :c08, after c07, 4d
      Pag Home              :c09, after c08, 2d
      Pag Noticias          :c10, after c09, 4d
    section Infraestrutura
      Subir Repo com Boilerplate  :done, d01, 2022-06-20, 3d
      Subir Repo do cluster       :done, d02, after d01, 2d
      Config ELK                  :d03, 2022-06-30, 2d
      Config captura S3           :d04, 2022-06-30, 2d
      Config captura S3           :d04, 2022-06-30, 2d
```

### Wireframes

https://www.figma.com/file/JUroMol4lQiPEtx6B1Axul/Farol-Verde---Wireframes?node-id=0%3A1

### Diagrama de Containers C4

![Screenshot from 2022-06-29 18-08-45](https://user-images.githubusercontent.com/2107018/176545307-f8ac4659-e055-4cfd-a681-f6f505666369.png)





