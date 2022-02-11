The Genesys Simulator in English is under constructor. Portuguese only.

GenESyS é um software gratuito de código aberto inspirado no Arena e objetiva ser um simulador genérico e expansível (_Generic and Expansible System Simulator_), capaz de simular sistemas contínuos e discretos utilizando diferentes técnicas de modelagem. Ele foi criado pelo professor Rafael Cancian e está sendo desenvolvido na Universidade Federal de Santa Catarina em linguagem C++ desde 2019 e consiste num núcleo de simulação orientado a eventos (como o Arena), ferramentas de suporte estatístico, um conjunto de componentes (blocos) e pode ser acessado por console, por uma interface gráfica (QT, em desenvolvimento) ou remotamente (socket IP, em desenvolvimento). Além de blocos análogos ao do software Arena, ele possui blocos que permitem a modelagem de sistemas contínuos por equações diferenciais e modelagem por cadeias de Markov e autômatos celulares.

A arquitetura geral do GenESyS é apresenta na figura 1, organizada em camadas. Nela, o principal componente é o **GenESyS Kernel**, responsável por fornecer todos os serviços de simulação de modelos. Ele deve ser ligado dinamicamente a um software qualquer para criar uma aplicação, como representado no componente **Applications**. Se a aplicação precisar, ela também pode ligar dinamicamente ferramentas de simulação (**Tools**) disponibilizadas pelo GenESyS. Por ser um simulador expansível, os comportamentos representados em modelo de simulação são \texttt{Plugins} que devem ser ligados dinamicamente ao **Kernel**, do mesmo modo que um **Parser**, já que plugins podem definir expressões que precisam ser avaliadas pelo parser. Na versão acadêmica as ligações dinâmicas estão desativadas e todos os componentes são compilados juntos, o que facilita a depuração e entendimento dos princípios de simulação.

![Figura 1](https://arquivos.ufsc.br/f/f32ff119fe194e6cae72/?dl=1)

As principais classes do **Kernel** do GenESyS associadas à simulação (classe **Simulator**) podem ser vistas na figura 2. O acesso a todas as demais classes se dá pela classe \texttt{Simulator}, que pode ser considerada a principal classe do GenESyS. Uma descrição geral e superficial das principais responsabilidades de cada classe apresentada nessa figura é dada a seguir:

* Simulator: Fornece acesso às classes associadas (**ParserManager**, **TraceManager**, etc).
* ParseManager: Conecta (carrega dinamicamente) um parser ao simulador.
* ExperimentManager: Gerencia experimentos de simulação, definindo cenários de simulação, parâmetros de entrada dos modelos e resultados a serem coletados em cada experimento.
* TraceManager: Gerencia os traces (ou logs) gerados pelo simulador e onde eles serão apresentado.
* PluginManager: Gerencia os plugins, permitindo inserir, excluir e encontrar plugins.
* PluginConnector: Define a forma como um plugin é inserido (carregado, conectado) ao simulador.
* Plugin: Permite criar um novo componente (ModelComponent) ou elemento (ModelElement) definido pelo plugin.
* ModelManager: Gerencia modelos de simulação, permitindo inserir, remover, carregar e salvar modelos.
* Model: Representa um modelo de simulação. Possivelmente a classe mais importante do GenESys. Fornece acesso às suas classes associadas (ModelInfo, ModelSimulation, ComponentManager, ElementManager, etc).
* ModelInfo: Guarda informações básicas sobre o modelo.
* ModelSimulation: Realiza a simulação do modelo, permitindo iniciar, pausar, continuar, parar a simulação, definir os parâmetros de simulação e obter acesso aos relatórios de simulação.
* Event: Representa um evento a ser simulado, e contém o tipo de evento (um ModelComponent), a entidade que gera esse evento e o instante de ocorrência do evento.
* ComponentManager: Gerencia componentes do modelo de simulação, permitindo, inserir, editar, remover e encontrar componentes.
* ModelComponent: Representa um comportamento que pode ser simulado e vinculado a um tipo de evento específico. Um componente é criado a partir de um plugin específico. Possui métodos que descrevem o comportamento simulado, que permitem verificar a corretude de seus parâmetros, carregar e salvar uma instância do componentes, entre outros. Componentes são inseridos no modelo para formar um fluxo ou processo pelo qual entidades devem seguir.
* ElementManager: Gerencia elementos do modelo de simulação, permitindo, inserir, editar, remover e encontrar elementos.
* ModelElement:Representa informações ou estruturas mais básicas que um componente, e são acessados apenas pelos componentes do modelo, não fazendo parte diretamente do fluxo do modelo.
* OnEventManager: Gerencia a interceptação de eventos gerados pelo simulador, como o início e término de uma simulação, a pausa de uma replicação, entre outros. Permite que outras classes possam ser notificadas quando um evento específico acontece.
* SimulationEventHandler: Um tipo que define uma função que intercepta um evento de simulação.
* SimulationControl: Representa um parâmetro de entrada ou de configuração do modelo, que pode ser ajustado em diferentes cenários de execução.
* SimulationResponse: Representa uma saída ou resposta gerada pela simulação de um modelo, que pode ser obtida em diferentes cenários de execução.

![Figura 2](https://arquivos.ufsc.br/f/a9455f2b0a734e01ae84/?dl=1)

GenESys stá disponível no GitHub pelo endereço [https://github.com/rlcancian/Genesys-Simulator](https://github.com/rlcancian/Genesys-Simulator). O GenESyS, em seu estado atual de desenvolvimento, não é instalado. Após fazer o download do repositório num sistema com Ubuntu basta executar os comandos da listagem abaixo para instalar os pacotes de dependência e compilar o GenESys e gerar o arquivo executável de uma aplicação que usa o simulador. Esses comandos assumem que o sistema possui apenas o _Ubuntu Desktop 20.04.3 LTS_ recém instalado. O arquivo executável criado após a compilação está localizado em "_./dist/Debug/GNU-Linux/build/Debug/GNU-Linux_" e tem o mesmo nome do projeto. A aplicação que será executada no GenESyS é especificada no seu único arquivo de configuração: **Traits.h**. Alternativamente pode-se executar o comando \texttt{make library}, e o simulador será compilado como uma biblioteca de ligação dinâmica **simulator.so** que pode ser usada em qualquer outro programa para dar suporte à simulação de sistemas. Na versão dos estudantes essa funcionalidade foi desabilitada para facilitar a depuração, assim como a ligação dinâmica de plugins de simulação e do parser que interpreta expressões existentes nos modelos de simulação.

echo "Atualizando pacotes e instalando dependencias";
sudo apt-get update;
sudo apt-get -y upgrade;
sudo apt-get -y install build-essential git  #gcc g++;
sudo apt-get -y install qt5-default qtcreator libqt5designer5  #qt5-qmake;
echo "Clonando repositorio do GenESyS";
git clone https://github.com/rlcancian/Genesys-Simulator;
echo "Compilando e executando";
cd 2019_2022_GenESyS;
make QMAKE=qmake;
./dist/Debug/GNU-Linux/Genesys-Simulator;

O autor sugere que se use a IDE _Apache Netbeans_ para trabalhar com o GenESyS em nível de desenvolvedor e como interessado no funcionamento de simuladores de sistemas. O código-fonte do GenESyS é organizado em pastas lógicas pelo NetBeans, o que facilita a compreensão de sua estrutura e organização. Para instalar o NetBeans, execute o comando _sudo apt-get -y install netbeans_ ou faça o download da versão mais atual no website da _Apache_. Após instalado, abra o NetBeans e realize os seguintes passos para habilitar projetos em C++: (1) Acesse o Menu _Tools_,_Plugins_. Vá na aba _Settings_ e ative a opção _Netbens 8.2 Plugin Portal_. (2) Na aba _Available Plugins_ clique no botão _Check for Newest_ e então instale o plugin _C/C++_. (3) Na aba _Installed_ ative todos os plugins da categoria "C/C++" (CPPLiteKit e C/C++). Com projetos em C++ habilitados, você pode abrir o projeto do GenESyS. Para isso, vá no menu _File_, _Open Project_ e selecione a pasta com o glone do repositório do GenESyS no github (_Genesys-Simulator_). Você já pode começar a usar/programar/desenvolver esse simulador pelo NetBeans.

Na janela de projetos do Netbeans aparecerá o projeto "GenesysSimulator". A estrutura de pastas que aparece nessa janela é lógica, e não física (não corresponde exatamente aos subdiretórios existentes no seu dispositivos de armazenamento). As principais pastas lógicas do GenESyS são as seguintes:
* applications.
* examples.
* kernel.
* plugins.

