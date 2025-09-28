# 🚀 Desafio 10: Ferramentas para Interagir com o Azure – Bootcamp Microsoft Azure AZ-900

Este repositório contém meu décimo desafio do bootcamp **Microsoft Azure AZ-900**, oferecido pela **DIO em parceria com a Microsoft**.  

O objetivo deste desafio é consolidar os conhecimentos sobre **formas de interagir com o Azure** e conceitos de **Azure Resource Manager (ARM), Azure Arc e Infraestrutura como Código**.

## Ferramentas para Interagir com o Azure

No laboratório, explorei diferentes formas de acessar e gerenciar recursos no Azure:

| Ferramenta           | Como Acessar                                              | Uso Ideal                                                                 |
|---------------------|-----------------------------------------------------------|--------------------------------------------------------------------------|
| **Portal do Azure**  | [portal.azure.com](https://portal.azure.com)             | Visualizar e gerenciar recursos via interface gráfica, dashboards e métricas. |
| **Azure PowerShell** | Instale o Azure PowerShell → abra o PowerShell → `Connect-AzAccount` | Automatização, scripts repetitivos e gerenciamento em larga escala.      |
| **Azure Cloud Shell**| Ícone >_ no portal do Azure → escolha Bash ou PowerShell | Acessar rapidamente o Azure via terminal sem instalar nada localmente.   |
| **Azure CLI**        | Instale a Azure CLI → abra o terminal → `az login`       | Automação via linha de comando, integração com pipelines DevOps e gerenciamento rápido. |

## Azure Resource Manager (ARM)

O **ARM** fornece uma camada de gerenciamento que permite criar, atualizar e excluir recursos dentro da assinatura do Azure. Ele permite:

- Organizar recursos em grupos lógicos.  
- Aplicar políticas e controle de acesso de forma centralizada.  
- Utilizar **modelos declarativos** (JSON ou Bicep) para **Infraestrutura como Código**, garantindo consistência e repetibilidade.

### Modelos ARM

- Arquivos JSON que descrevem recursos e configurações do Azure.  
- Sintaxe declarativa e modular.  
- Permite validação antes da implantação e orquestração de recursos.  
- Pode ser exportado e reutilizado em diferentes assinaturas ou ambientes.
  
## Azure Arc

O **Azure Arc** permite gerenciar recursos que **não estão hospedados nativamente no Azure**, como servidores físicos, máquinas virtuais on-premises ou em outras nuvens. Ele possibilita:

- Centralizar gerenciamento.  
- Aplicar políticas consistentes.  
- Monitorar recursos híbridos e multicloud.

## Infraestrutura como Código (IaC)

- Garante **consistência na implantação de recursos**.  
- Facilita **automação e repetição de implantações**.  
- Pode ser implementada usando **modelos ARM JSON** ou **Bicep**, que simplifica a criação de templates.
