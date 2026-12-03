# Projeto_Final_IA025

Projeto final da disciplina **IA025 - Aprendizado Profundo**, voltado à segmentação tridimensional multimodal do hipocampo em exames de ressonância magnética (MRI) ponderados em T1 (conjunto HarP). A abordagem combina uma U-Net 3D com codificadores textuais (BERTimbau e BioBERT), baseada na arquitetura TextBraTS, para orientar a segmentação (lado esquerdo, direito ou bilateral) por meio de comandos em linguagem natural.

## Estrutura do Repositório

* **`ia025_projeto_final_versao_multimodal.ipynb`**: notebook (Google Colab) contendo a versão mais recente do código utilizado para pré-processamento, treinamento e avaliação dos modelos.
* **`comandos_segmentacao.csv`**: comandos textuais em português brasileiro utilizados no treinamento e avaliação com o BERTimbau.
* **`comando_segmentacao_ingles.csv`**: comandos textuais em inglês utilizados nos experimentos comparativos com o BioBERT.
* **`resultados_comparacao_modelos_95.csv`**: métricas extraídas na comparação entre os modelos utilizando a distância de Hausdorff no percentil 95 (HD95).
* **`resultados_comparacao_modelos.csv`**: métricas extraídas na comparação entre os modelos utilizando a distância de Hausdorff padrão.
