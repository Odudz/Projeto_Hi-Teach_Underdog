<h1 align="center">Project_Hi-Teach_Underdog</h1>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/Status-Online-%232ea44f?style=for-the-badge">
  <img alt="Hosting" src="https://img.shields.io/badge/Hosting-InfinityFree-%23000000?style=for-the-badge">
</p>

<h3 align="center">Tech Stack & Technologies</h1>
<p align="center">
  <img alt="PHP" src="https://img.shields.io/badge/PHP-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-%234479A1.svg?style=for-the-badge&logo=mysql&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-%23F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=black">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white">
  <img alt="Jitsi" src="https://img.shields.io/badge/Jitsi-%231D76DB.svg?style=for-the-badge&logo=jitsi&logoColor=white">
</p>

<p align="center">
  <strong>Portugues</strong>
  &nbsp;|&nbsp;
  <a href="./README_en.md">English</a>
</p>

---

## Sobre o projeto

O site **Hi-teach** é um projeto integrador desenvolvido com o objetivo de ser um Ambiente Virtual de Aprendizagem (AVA).
Fornecendo aos alunos um site completo de aprendizagem, onde podem assistir aulas (ao vivo ou gravadas), discutir em fóruns
com outros usuários e ter acesso a materiais complementares de estudo. A plataforma também fornece um espaço para os professores
que podem postar seus conteúdos e acompanhar o aprendizado dos alunos. Também conta com um sistema de moderação para impedir
que conteúdos proibidos sejam postados e garantir a legitimidade dos professores

**Acesso:** https://hi-teach.infinityfreeapp.com (hospedagem prevista até out/2027)

### Criação e Diferenciais 

A criação do Hi-Teach surgiu como um desafio da equipe para desenvolver um site completo, funcional e diferente das plataformas tradicionais de ensino online. Nosso objetivo foi construir um espaço que centralizasse o aprendizado, reunindo aulas, discussões entre alunos e professores e materiais complementares (recursos que costumam faltar na maioria dos sites do gênero).

Além disso, integramos elementos de rede social, permitindo personalizar o perfil, conectar-se com outros usuários e trocar mensagens de texto. Com isso, buscamos incentivar uma comunidade de estudo mais próxima e colaborativa.

## Tecnologias

- **Back-end:** PHP
- **Front-end:** HTML, CSS e JavaScript
- **Banco de dados:** MySQL
- **Transmissões ao vivo:** [Jitsi/JaaS ou meet.jit.si]
- **Hospedagem:** InfinityFree


## Funcionalidades por Perfil

### Aluno 
* **Cursos e Sala Virtual:** Explora matérias e cursos, realizar matrículas, assiste às videoaulas e acompanha seu progresso dentro de cada curso
* **Materiais e Atividades:** Baixa materiais de apoio e envia respostas para as atividades propostas
* **Avaliação dos conteúdos:** Pode avaliar os professores e as aulas realizadas
* **Participar de aulas ao vivo:** Participa de aulas ao vivo criadas por professores podendo interagir durante as mesmas
* **Fórum e Rede Social:** Criam tópicos e respostas nos fóruns, envio de mensagens privadas, gerencia amizades ou bloqueios e pode ver o status de outros perfis

### Professor 
* **Cursos:** Gerencia seus cursos, cria novas turmas/conteúdos, organiza aulas e publica materiais de apoio na sala virtual.
* **Atividades e Correções:** Cria e edita atividades (com prazo opcional) e corrige as entregas dos alunos com nota e feedback.
* **Aulas ao Vivo:** Cria e conduz transmissões ao vivo.
* **Fórum e Comunidade:** Abre tópicos de discussão nos fóruns e interage com alunos e demais usuários.
* **Acesso ao painel de professor**

### Moderador
* **Denúncias:** Filtra e analisa denúncias por categoria, visualiza o contexto do post/tópico, anexos e histórico do autor, e resolve ocorrências (mantendo ou removendo o conteúdo).
* **Sanções e Auditoria:** Aplica ou revoga banimentos e silenciamentos (de 1, 7, 30 ou 90 dias)
* **Gestão de Conteúdo e Lives:** Acompanha lives em andamento, pode encerrar transmissões se necessário e gerencia matérias, cursos e tópicos no painel de moderação.
* **Acesso ao painel de administração**


## Como Rodar localmente

### Pré-requisitos
* **PHP 8+** com a extensão **OpenSSL** habilitada (necessária para assinatura de tokens JWT nas aulas ao vivo).
* **MySQL** ou **MariaDB** com suporte a `utf8mb4`.
* Servidor web local (Ex: **XAMPP**)

### Passo a Passo

1. **Clone ou extrai o projeto na pasta do servidor local**
2. **Inicie o Apache e o MySQL/MariaDB no seu ambiente local**
3. **Configure o banco de dados**
     * Rodar o script config/hi_teach.sql para fazer a configuração local e criação do banco de dados
4. **Abra no navegador**
     * OBS: a URL pode variar de acordo com sua organização de pastas


<p align="center">
  Desenvolvido por Arcanjowz, leonardoe10, LSantos007, Mati-Limas and Odudz
</p>
