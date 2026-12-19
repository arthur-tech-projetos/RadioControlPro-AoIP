# Radio Control Pro – AoIP

Manda o áudio do estúdio pra outro PC pela rede local, sem link físico.
O transmissor roda no Windows e o receptor no Linux (servidor de streaming/processamento).

- UDP, 16 bits estéreo, 48 kHz, sem compressão
- VU estéreo (L/R) na tela
- Pode rodar escondido na bandeja do sistema

Site: https://radiocontrolpro-aoip.lovable.app/

## Transmissor (Windows)
    pip install customtkinter pyaudio numpy pystray Pillow
    python transmissor.py

## Receptor (Linux)
    pip3 install customtkinter pyaudio numpy pystray Pillow
    python3 receptor.py
