---
title: Installare il connettore Commerce Optimizer e verificare la sincronizzazione
description: Utilizza Adobe CX Enterprise Coworker per installare il connettore Commerce Optimizer su Commerce PaaS, abilitare l’integrazione e verificare la sincronizzazione iniziale del catalogo.
feature:
  - Paas
  - Install
  - Integration
  - Catalog Management
topic: Commerce
role: Admin, User
level: Intermediate
doc-type: Technical Video
duration: 328
last-substantial-update: 2026-12-14
jira: KT-23401
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: ef0c45ae-6bee-4821-a65e-e1e118e8a01c
    internal-label: Commerce Optimizer
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
TQID: https://experienceleague.adobe.com/nryhlpvV5S1RIrVY2wpG7i0vNmt0EMwCsN0IFEX6sC4
source-git-commit: 784cb93358e13c078cb3b29ebcf723c2cc0e10d6
workflow-type: tm+mt
source-wordcount: '229'
ht-degree: 0%
---
# Installare il connettore Commerce Optimizer e verificare la sincronizzazione

Scopri come Adobe CX Enterprise Coworker ti guida attraverso l’installazione del connettore Adobe Commerce Optimizer su Adobe Commerce su infrastrutture cloud (PaaS), l’abilitazione dell’integrazione e la verifica della sincronizzazione iniziale del catalogo. Questa sessione continua la serie dopo aver raccolto i dettagli di connessione e le credenziali API.

## A chi serve questo video?

* Amministratori Adobe Commerce
* Utenti che impostano un’integrazione Commerce Optimizer assistita da Coworker con un back-end Commerce

## Contenuto video

* Utilizza il comando Compositore di Coworker e Copilot in VS Code per installare il connettore, convalidare le modifiche locali e distribuirle nell’ambiente Commerce Cloud.
* Abilita l&#39;integrazione con `bin/magento aco:config:init`, utilizzando l&#39;ID organizzazione, l&#39;ID tenant, l&#39;ID client e il segreto client raccolti per la connessione. L’ID tenant è l’ID istanza di Commerce Optimizer.
* Verificare la sincronizzazione iniziale in **Sistema > Trasferimento dati > Stato sincronizzazione feed dati** in Amministrazione Commerce e **Sincronizzazione dati** in Commerce Optimizer.

Mantieni private le credenziali API, in particolare il segreto client. Questa procedura dettagliata per il connettore si applica ai backend di Adobe Commerce Cloud o Commerce con hosting autonomo; saltala se utilizzi un back-end di e-commerce diverso.

Con il connettore installato e la sincronizzazione del catalogo verificata, torna a Collaboratore per il passaggio successivo nell’implementazione.

>[!VIDEO](https://video.tv.adobe.com/v/3510545?captions=ita&learn=on)
