## Destacando Camada de Serviços Propostos

|  VERBO  |  EndPoint  |  Método (em RestApiController)  |
|:---:|:---|:---|
|POST|/api/unidade/|String incluirUnidadeSaude(UnidadeSaude, UriComponentsBuilder)|
|GET|/api/especialidade/{id}|consultarEspecialidade(long)|
|GET|/api/unidade/{id}|consultarUnidadeSaude(long)|
|GET|/api/geral/medicos/{id}|calcularMediaMedicoPacienteDia(long)|
|GET|/api/geral/situacao/|getSituacaoGeralQueixas()|
|GET|/api/unidade/busca/|consultarUnidadeSaudePorBairro(String)|
|POST|/api/queixa/|abrirQueixa(Queixa, UriComponentsBuilder)|
|GET|/api/queixa/{id}|consultarQueixa(long)|
|PUT|/api/queixa/{id}|updateQueixa(long, Queixa)|
|DELETE|/api/queixa/{id}|deleteUser(long)|
|POST|/api/queixa/fechamento|fecharQueixa(Queixa)|
|GET|/api/especialidade/unidades/|consultaEspecialidadeporUnidadeSaude(int)|
|GET|/api/unidade/|getAllUnidades()|
|POST|/api/especialidade/|String incluirEspecialidade(Especialidade, UriComponentsBuilder)|
|GET|/api/queixa/|List<Queixa> listAllUsers()|

[Teste com Postman](https://www.getpostman.com/collections/c1ac681f04dae64d3c79)!