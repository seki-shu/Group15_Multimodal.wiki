# 「Multimodal Machine Learning: A Survey and Taxonomy」
## 1.Introduction  
5つtechnical challengeがある  
1. Representation  
1. Translation  
1. Alignment  
1. Fusion  
1. Co-learning  
  
## 2.Application
* AVSR
  * 音声+画像。
　* 被験者が「がーがー」と言う人の唇を見ながら「ばーばー」という音節を聞くと、「だーだー」という第3の音が知覚された。
　* AMI Meeting Corpus -> more than 100 hours of video recordings of meetings, all fully transcribed and annotated 
* SEMAINE -> study interpersonal dynamics between speakers and listeners

## 3.Multimodal Representations
* Joint Representations -> 各モーダルへの入力を共通のspaceにprojectする. best suited for situations when all of the modalities
are present during inference.
* Coordinated Representations -> 各モダリティがCoordinated multimoda spaceへの写像が存在する。e.g. minimize cos distance, maximize correlation, Enforcing partial order.　様々な論文紹介有 suitable for applications where only one modality is present at test time
* coordinated spaces have, so far, been mostly limited to two modalities.

