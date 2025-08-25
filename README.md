# DesafioIntroAwsDio

**Data:** 25/08/2025  
**Empresa:** Abstergo Industries  
---

## Introdução  

A Abstergo Industries é uma empresa farmacêutica fictícia com o objetivo final de atuar como revendedora para farmácias que atendem diretamente o cliente final. Na prática, funciona como um hub de distribuição de medicamentos e produtos farmacêuticos.  

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries. O objetivo do projeto foi elencar 3 serviços AWS que permitissem a diminuição de custos imediatos, além de melhorar a escalabilidade e a confiabilidade dos processos internos da empresa.  


## Descrição do projeto  

### Etapa 1  
- Nome da ferramenta: Amazon S3 (Simple Storage Service)  
- Foco da ferramenta: Armazenamento seguro, escalável e de baixo custo.  
- Descrição de caso de uso:  
  A Abstergo Industries possui uma grande quantidade de dados relacionados a pedidos, notas fiscais e históricos de clientes, atualmente armazenados em servidores locais.  
  A migração para o Amazon S3 reduz custos de infraestrutura física, garante maior durabilidade dos dados e facilita o compartilhamento seguro com parceiros. Além disso, a empresa pode implementar políticas de **lifecycle** para reduzir custos com armazenamento de longo prazo, pagando apenas pelo que utiliza.  


### Etapa 2  
- Nome da ferramenta: Amazon RDS (Relational Database Service)  
- Foco da ferramenta: Banco de dados gerenciado e altamente disponível.  
- Descrição de caso de uso: 
  Os sistemas internos da Abstergo Industries necessitam de um banco de dados robusto para gerenciar informações de estoque, clientes e fornecedores. Com o Amazon RDS, a empresa elimina a necessidade de manutenção manual de servidores de banco de dados, reduzindo custos com equipe de TI e evitando paradas não planejadas. O serviço garante backups automáticos e escalabilidade conforme o crescimento da empresa.  


### Etapa 3  
- Nome da ferramenta: Amazon CloudFront  
- Foco da ferramenta: Distribuição de conteúdo com baixa latência e custo reduzido.  
- Descrição de caso de uso: A empresa planeja disponibilizar um portal para farmácias parceiras realizarem pedidos online.  
  Para garantir acesso rápido e seguro em todo o Brasil, o Amazon CloudFront será utilizado como CDN, distribuindo o conteúdo de forma otimizada e reduzindo custos de largura de banda. Essa abordagem melhora a experiência do usuário e diminui a sobrecarga nos servidores centrais.  


## Conclusão  

A implementação de **Amazon S3**, **Amazon RDS** e **Amazon CloudFront** permite à Abstergo Industries modernizar sua infraestrutura digital, reduzir custos operacionais e oferecer maior confiabilidade aos parceiros de distribuição.
