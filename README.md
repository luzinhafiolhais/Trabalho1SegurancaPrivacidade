Benchmarking de Algoritmos Criptográficos (AES, RSA, SHA-256)

Este projeto foi desenvolvido no âmbito da unidade curricular de Segurança e Privacidade. O objetivo é realizar uma análise comparativa de desempenho entre algoritmos de cifragem simétrica (AES-256), assimétrica (RSA-2048) e funções de hashing (SHA-256), utilizando ficheiros com tamanhos variáveis de 8 bytes a 2 MiB.
 
 Funcionalidades
 - Geração Automática de Dados: Criação de ficheiros binários aleatórios para testes.
 - Medição de Alta Precisão: Utilização de time.perf_counter() para capturar tempos em microssegundos ($\mu s$).
 - Rigor Estatístico: Implementação de fase de warmup, múltiplas execuções (30 runs) e filtragem automática de outliers (10%).Visualização: Geração de gráficos comparativos e tabelas de desempenho.
 
 Tecnologias Utilizadas
 - Python 3.12+
 - Cryptography.io: Primitivas criptográficas de baixo nível (hazmat).
 - Pandas & Matplotlib: Processamento de dados e geração de gráficos.
 
 Estrutura do Projeto
 - generate_files.py: Script para criar o dataset de teste.
 - aes_bench.py: Implementação e testes do AES-256 no modo CTR.
 - rsa_bench.py: Implementação do esquema híbrido RSA-2048 com SHA-256.
 - sha_bench.py: Medição de performance da geração de digests SHA-256.
 - results/: Pasta contendo os ficheiros CSV com as métricas recolhidas.
 - plots/: Gráficos de performance gerados.
 
 Resumo de Resultados
 O estudo revelou disparidades críticas de performance, fundamentais para a arquitetura de sistemas seguros:
 1- AES-256 (CTR): Performance linear e extremamente rápida, ideal para dados volumosos.
 2- RSA-2048: Decifragem até 10x mais lenta que a cifragem, tornando-o inviável para processamento direto de ficheiros grandes (necessitando de esquemas híbridos).
 3- SHA-256: A operação mais eficiente, com tempos de execução marginais mesmo em ficheiros de 2 MiB.
 ![Gráfico de Resultados](<img width="640" height="480" alt="aes_encryption_decryption_plot" src="https://github.com/user-attachments/assets/af8ca63b-cdd5-4b69-b60d-3a6cdb428651" />
aes_encryption_decryption_plot.png)
 ![Gráfico de Resultados](sha_plot.png)<img width="640" height="480" alt="rsa_decryption_plot" src="https://github.com/user-attachments/assets/cf5bad12-0ff4-4646-b0ba-bbe0e13a2129" />
<img width="640" height="480" alt="sha_plot" src="https://github.com/user-attachments/assets/f50eed69-5ba4-4066-8229-bd4c46b2c7bc" />
 ![Gráfico de Resultados](![Uploading rsa_decryption_plot.png…]()
rsa_decryption_plot.png)
  ![Gráfico de Resultados](rsa_encryption_plot.png<img width="640" height="480" alt="rsa_encryption_plot" src="https://github.com/user-attachments/assets/e9cdf9f0-f758-4aa5-821f-615b04cfc67b" />
)
 Como Executar
1- Instale as dependências: Bashpip install cryptography pandas matplotlib
2- Gere os ficheiros de teste: Bashpython generate_files.py
3- Execute os benchmarks:Bashpython aes_bench.py
python rsa_bench.py
python sha_bench.py


Autor: [Ana Isaura Silva, Isomar Junior, Maria da Luz Fiolhais]Unidade Curricular: Segurança e Privacidade | 2025/2026
