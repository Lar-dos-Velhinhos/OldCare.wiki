# Oldcare - Cuidando com amor

<div id='historico-revisao'></div>

## Histórico de revisão

<table>
    <thead>
        <th style="width: 25%;">
            Data
        </th>
        <th style="width: 25%;">
            Versão
        </th>
        <th style="width: 25%;">
            Descrição
        </th>
        <th style="width: 25%;">
            Participantes
        </th>
    </thead>
    <tbody>
        <tr>
            <td>
                10/08/2021
            </td>
            <td>
                0.1
            </td>
            <td>
                Criação do documento e preenchimento dos primeiros tópicos
            </td>
            <td>
                Abiratan Lopes, Brewerton Santos, Gizele Bedaque, Juan Rodrigues
            </td>
        </tr>
        <tr>
            <td>
                14/08/2021
            </td>
            <td>
                0.2
            </td>
            <td>
                Migração do documento visão e relatórios de reunião para o github. Criação de novas regras de negócio (2 à 12)
            </td>
            <td>
                Abiratan Lopes, Brewerton Santos, Juan Rodrigues
            </td>
        </tr>
        <tr>
            <td>
                17/08/2021
            </td>
            <td>
                0.3
            </td>
            <td>
                Desenvolvimento dos tópicos que estavam em branco (com exceção do item "4.1 - avaliação de concorrentes").
            </td>
            <td>
                Abiratan Lopes, Brewerton Santos, Juan Rodrigues
            </td>
        </tr>
        <tr>
            <td>
                21/08/2021
            </td>
            <td>
                0.4
            </td>
            <td>
                Criação do diagrama de classes e caso de uso de autenticação e cadastro de usuário; Adição de 2 novas regras de negócio (13, 14).
            </td>
            <td>
                Abiratan Lopes, Brewerton Santos, Juan Rodrigues
            </td>
        </tr>
    </tbody>
</table>

<br>
<div id='objetivo-documento'></div>

# 1 - Objetivo do documento
Este documento visão foi desenvolvido para registrar especificações, regras e planos com relação ao projeto. Composto por regras de negócio, análise recursos, usuários e outros tópicos. O documento é repleto de termos técnicos, suas definições podem ser encontradas no item [***1.4 - Definições, acrônimos e abreviações***](#def-acro-abre).

<div id='objetivos'></div>

## 1.1 - Objetivos
O Oldcare está sendo desenvolvido como ferramenta de apoio aos colaboradores da instuição. Envolvendo setor administrativo, tesouraria e enfermagem (registro de informações sobre os internos e suas particularidades).  Seu objetivo é agilizar e organizar de forma acessível as informações, recursos e informações públicas.

<div id='abrangencia-projeto'></div>

## 1.2 - Abrangência do projeto
O Oldcare é um projeto de software sob medida, voltado para uma instituição especifica (Lar dos velhinhos - Guaratinguetá/SP) e sem o objetivo de adaptação para outra instituição no futuro.

O projeto isa atender as necessidades relacionadas ao controle de internos para moradores de uma casa de repouso, funcionários, administradores e sociedade envolvida.

O Sistema terá como usuários principais os assistentes sociais, familiares e responsáveis.

Os principais produtos do desenvolvimento do projeto são: Controle de informações dos internos e responsáveis de forma segura e de fácil acesso; Controle e disponibilidade de vagas disponíveis no lar de repouso. Controle e agenda de dietas conforme morbidades e patologias; Controle de medicação.

<div id='justificativa'></div>

## 1.3 - Justificativa
No gerenciamento de uma casa de repouso, alguns processos rotineiros podem ser bastante difíceis de gerenciar com o aumento de moradores e morbidades apresentadas. A administração também é afetada. As informações são constantemente atualizadas e sendo assim, os processos manuais exigem maior disponibilidade de tempo e atenção além de estarem mais sujeitos a erros ou mesmo perda de dados.  

O projeto visa facilitar o gerenciamento e controle de alguns processos rotineiros, facilitando o dia-a-dia e dando suporte para melhoria na qualidade de vida dos moradores.

Além de tornar mais ágil o processo de acesso a informação dentro do ambiente, o projeto Oldcare facilita a disponibilidade de informações exigidas pelo poder público, enquanto atende as normas legais de proteção de dados (LGPD).

<div id='def-acro-abre'></div>

## 1.4 - Definições, acrônimos e abreviações
**COREN** - Conselho Regional de Enfermagem;

**LGPD** - Lei geral de proteção de dados;

**MVC** - Modelo, visão e controlador;

**OldCare** - Nome do projeto;

**ServerSide** - Operações por parte do servidor.

<br>
<div id='descricao-problemas'></div>

# 2 - Descrição dos problemas

## Problemas

<details><summary>1 - Ausência de controle das informações da entidade</summary>
    <p>
        <table>
            <tbody>
                <tr>
                    <th style="width: 25%;">
                        Problema
                    </th>
                    <td>
                        Ausência de controle das informações da entidade 
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Afeta
                    </th>
                    <td>
                        Entidade/Diretoria/Funcionários
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Impacto
                    </th>
                    <td>
                        Dificuldade em atender as exigências da LGPD pela ausência de segmentação no controle de acesso.
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Solução
                    </th>
                    <td>
                        Virtualização dos dados e restrição de acesso às informações através de do sistema via autenticação e autorização dos usuários.
                    </td>
                </tr>
            </tbody>
        </table>
    </p>
</details>

</br>

<details><summary>2 - Registro e armazenamento inadequados</summary>
    <p>
        <table>
            <tbody>
                <tr>
                    <th style="width: 25%;">
                        Problema
                    </th>
                    <td>
                        Registro e armazenamento inadequados
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Afeta
                    </th>
                    <td>
                        Entidade/Diretoria/Funcionários
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Impacto
                    </th>
                    <td>
                        Dificuldade no resgate e atualização das informações.
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Solução
                    </th>
                    <td>
                        Organizar e entregar os dados de forma otimizada por meio de um sistema de gerenciamento.
                    </td>
                </tr>
            </tbody>
        </table>
    </p>
</details>

</br>

<details><summary>3 - Ausência de página institucional na internet para expor informações e documentos exigidos pelo poder público.</summary>
    <p>
        <table>
            <tbody>
                <tr>
                    <th style="width: 25%;">
                        Problema
                    </th>
                    <td>
                        Ausência de página institucional na internet para expor informações e documentos exigidos pelo poder público. 
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Afeta
                    </th>
                    <td>
                        Entidade/Diretoria/Poder público
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Impacto
                    </th>
                    <td>
                        Suspensão de subsídios recebidos pela entidade. 
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Solução
                    </th>
                    <td>
                        Cumprir as exigências do poder público na divulgação de informações e documentos através de página na internet.
                    </td>
                </tr>
            </tbody>
        </table>
    </p>
</details> 

</br>

<details><summary>4 - Deficiência na divulgação da entidade para a comunidade</summary>
    <p>
        <table>
            <tbody>
                <tr>
                    <th style="width: 25%;">
                        Problema
                    </th>
                    <td>
                        Deficiência na divulgação da entidade para a comunidade
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Afeta
                    </th>
                    <td>
                        Entidade
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Impacto
                    </th>
                    <td>
                        Baixo engajamento da comunidade na colaboração com a entidade.
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Solução
                    </th>
                    <td>
                        Divulgar as atividades realizadas com os internos de forma a conscientizar as pessoas a colaborar.
                    </td>
                </tr>
            </tbody>
        </table>
    </p>
</details>

</br>

<details><summary>5 - Falta de gerenciamento otimizado das informações internas</summary>
    <p>
        <table>
            <tbody>
                <tr>
                    <th style="width: 25%;">
                        Problema
                    </th>
                    <td>
                        Falta de gerenciamento otimizado das informações internas 
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Afeta
                    </th>
                    <td>
                        Entidade/Diretoria/Colaboradores
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Impacto
                    </th>
                    <td>
                        Lentidão no processo de acesso à informação.
                    </td>
                </tr>
                <tr>
                    <th style="width: 25%;">
                        Solução
                    </th>
                    <td>
                        Gerenciar informações por meio de um sistema que integre todos os setores. 
                    </td>
                </tr>
            </tbody>
        </table>
    </p>
</details>
<br>

<div id='partes-envolvidas'></div>

<br>

# 3 - Partes envolvidas

## Departamentos

<table>
    <theader>
        <tr>
            <th>
                Cozinha
            </th>
            <th>
                Enfermaria
            </th>
        </tr>
        <tr>
            <th>
                Secretaria
            </th>
            <th>
                Tesouraria
            </th>
        </tr>
    </theader>
</table>

<br>

## Usuários

<table>
    <thead>
        <th style="width: 33.3%;">
            Nome
        </th>
        <th style="width: 33.3%;">
            Descrição
        </th>
        <th style="width: 33.3%;">
            Responsabilidade
        </th>
    </thead>
    <tbody>
        <tr>
            <td>
                Administrador
            </td>
            <td>
                Controle total sobre os outros grupos e usuários individuais, Acesso total a informações do sistema e atribuição de acesso.
            </td>
            <td>
                Gerenciar o acesso as informações por determinado grupo/usuário e atribui ou restringe acesso.
            </td>
        </tr>
        <tr>
            <td>
                Secretário(a)
            </td>
            <td>
                Acesso e permissão de criação e edição de informações relativas aos internos. Exceto área financeira, enfermaria e controle de acesso.
            </td>
            <td>
                Leitura e escrita de: cadastro de internos; responsáveis e funcionários; Histórico dos internos e ocorrências; Registro clínico e patologias; Emissão de relatórios.
            </td>
        </tr>
        <tr>
            <td>
                Tesoureiro(a)
            </td>
            <td>
                Acesso as informações financeiras. 
            </td>
            <td>
                Leitura e escrita de: Documentos; Registros financeiros gerais; Emissão de relatórios
            </td>
        </tr>
        <tr>
            <td>
                Enfermeiro(a) 
            </td>
            <td>
                Acesso as informações médicas do interno.
            </td>
            <td>
                Leitura e escrita de informações referentes as prescrições médicas.
            </td>
        </tr>
    </tbody>
</table>

<div id='desc-solucao-prop'></div>

# 4 - Descrição da solução proposta

Será desenvolvido um sistema para o gerenciamento das informações e documentos da entidade. O sistema também oferecerá funcionalidade de cadastro, edição de dados dos internos, responsáveis e funcionários. Bem como registrar histórico de ocorrência dos internos, registro clínico, prescrição médica, medicação e emissão de relatórios necessários ao gerenciamento da entidade. 

 

O Sistema também deve conter uma página pública para divulgação de informações da entidade para os visitantes sem a necessidade de autenticação.

<div id='avaliacao-concorrentes'></div>

## 4.1 - Avaliação de concorrentes

...

<br>
<div id='forma-monetizacao'></div>

# 5 - Forma de monetização

O sistema é voltado para uma entidade social e em contexto filantrópico. Está sendo desenvolvido como trabalho de conclusão de curso por alunos da faculdade, não havendo formas de monetização.

<br>
<div id='restricoes-projeto'></div>

# 6 - Restrições do Projeto

## Restrições gerais

* Atender as diretrizes da LGPD;
* Prazo de desenvolvimento e conclusão até o final do 5º semestre;
* Sistema Web

<br>

## Características do ambiente de produção (Servidor)
**CPU:** Intel Core I3 5° geração ou superior;

**Memória RAM:** 4 Gbs ou superior;

**Armazenamento:** SSD 240 gbs+ ou HD 500 gbs+

**Sistema Operacional:** Ubuntu 20.04 ou superior;

<br>

## Ferramentas de desenvolvimento
**IDEs:** JetBrains Rider, Visual Studio 2019/2022 (Preview);

**Banco de dados:** Microsoft Sql Server;

**Criação/Edição de imagens:** PhotoShop;

**Documentação, Gestão do projeto e Versionamento:** Github.


<br>
<div id='visao-geral-sistema-modelo-prototipo'>

# 7 - Visão geral do sistema, Modelo Conceitual e protótipos

Segue abaixo todas as regras de negócio e diagrama de casos de uso referentes ao sistema.

<div id='regras-negocio'></div>

## 7.1 - Regras de negócio

<table>
    <thead>
        <th style="width: 10%;">
            Código
        </th>
        <th style="width: 10%;">
            Descrição
        </th>
    </thead>
    <tbody>
        <tr>
            <td>
                RN001
            </td>
            <td>
                Todo interno deve ter uma ficha com suas informações médicas e pessoais. 
            </td>
        </tr>
        <tr>
            <td>
                RN002
            </td>
            <td>
                Enfermaria deve ter acesso restrito a informações sigilosas dos internos.
            </td>
        </tr>
        <tr>
            <td>
                RN003
            </td>
            <td>
                Cada interno deve estar alocado em um quarto específico.
            </td>
        </tr>
        <tr>
            <td>
                RN004
            </td>
            <td>
                O número de internos em um quarto não deve exceder a capacidade máxima descrita.
            </td>
        </tr>
        <tr>
            <td>
                RN005
            </td>
            <td>
                Quartos masculinos não devem conter internas femininas assim como o contrário também não deve ser possível.
            </td>
        </tr>
        <tr>
            <td>
                RN006
            </td>
            <td>
                As anotações referêntes a um(a) interno(a) devem ter sua data e hora registrados sem necessidade de preenchimento manual.
            </td>
        </tr>
        <tr>
            <td>
                RN007
            </td>
            <td>
                Registro de medicamentos de internos(as) devem conter  um anexo de prescrição médica. 
            </td>
        </tr>
        <tr>
            <td>
                RN008
            </td>
            <td>
                Cadastro de enfermeiros(as) devem conter o COREN.
            </td>
        </tr>
        <tr>
            <td>
                RN009
            </td>
            <td>
                Registro de medicamentos de internos(as) deve conter o COREN do enfermeiro responsável.
            </td>
        </tr>
        <tr>
            <td>
                RN010
            </td>
            <td>
                Todo registro de despesa deve estar associado a um anexo comprovante (recibo, nota fiscal, etc).
            </td>
        </tr>
        <tr>
            <td>
                RN011
            </td>
            <td>
                30% da renda líquida mensal do(a) interno(a) deve ser controlado separadamente para despesas específicas.
            </td>
        </tr>
        <tr>
            <td>
                RN012
            </td>
            <td>
                No registro de despesa deve constar a origem do recurso.
            </td>
        </tr>
        <tr>
            <td>
                RN013
            </td>
            <td>
                Os itens de estado civil devem ser exibidos em ordem alfabética.
            </td>
        </tr>
        <tr>
            <td>
                RN014
            </td>
            <td>
                Os itens de escolaridade devem ser exibidos em ordem de complexidade.
            </td>
        </tr>
    </tbody>
</table>

# 8 - Diagrama de classes

<img src="https://i.imgur.com/emErDPa.png">

# 9 - Diagramas de caso de uso

## Autenticação

<img src="https://i.imgur.com/ysVNBjE.png">