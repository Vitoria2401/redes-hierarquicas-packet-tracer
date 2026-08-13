# Atividade Prática - Rede Hierárquica

## 🎥 Demonstração em Vídeo
▶️ [Assistir ao vídeo da demonstração no Google Drive]((https://drive.google.com/file/d/1GSdADx4nYV7SzJTo6kr5-xKxHA00DfVA/view?usp=sharing).)

---

## 📌 Observações de Implementação
Durante a execução da atividade, foram necessárias algumas etapas de ajustes e validação (*troubleshooting*):


* **Ajuste de Interfaces:** Ativação e configuração da interface do roteador Core (`Roteador-Core-4331`) via comandos CLI.
* **Verificação de Endereçamento:** Validação do endereçamento IP estático nos PCs de cada setor (Laboratório e Secretaria) com o Gateway `192.168.1.1`.
* **Resolução no Modo Simulation:** Durante os testes do envio de PDU entre o `PC-Lab02` e o `PC-Sec01`, a lista de eventos acumulou pacotes anteriores, sendo necessário limpar o histórico de eventos (*Reset Simulation*) para que a nova simulação ICMP transitasse com sucesso através das três camadas da rede.
