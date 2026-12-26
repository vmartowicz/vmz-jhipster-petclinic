# Petclinic: JHipster monolith

**How do you keep a Java application up to date without rewriting it?** This repository takes Petclinic, the Spring demo application, and moves it forward one version at a time: from Spring Boot 3.4 to 4.2, and from JHipster 8.8 to 9.5.

![List of pets in the application](images/petclinic.png)

- **Architecture:** a Spring Boot (Java 21) and Angular monolith, with PostgreSQL in production. There is one artifact to deploy and one database to run.
- **Model:** the domain is described in [`jhipetclinic.jdl`](../jhipetclinic.jdl), and JHipster generates the CRUD from it, from the database to the screen.
- **What I did:** the modelling, the dataset, the audit of changes with JaVers and the version upgrades, which you can follow step by step in [the history](https://github.com/vmartowicz/vmz-jhipster-petclinic/commits/main).
- **Same domain, other architectures:** [microservices](https://github.com/vmartowicz/vmz-jhipster-petclinic-microservices) and [hexagonal architecture with Seed4J](https://github.com/vmartowicz/vmz-seed4j-petclinic).

To run the project, see the [setup instructions](../README.md).

I am Vincent Martowicz, a freelance Java developer and architect based in Bordeaux, France. [Website](https://www.vincent-martowicz.fr/) · [Malt](https://www.malt.fr/profile/vmartowicz) · [LinkedIn](https://www.linkedin.com/in/vincentmartowicz/)
