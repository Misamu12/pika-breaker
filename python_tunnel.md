 history
    1  ls
    2  cd ..
    3  cd .
    4  cd ..
    5  cd ../../
    6  ls
    7  cd home
    8  ls
    9  clear
   10  cd ../../
   11  cd ..
   12  ls
   13  cd home
   14  ls
   15  cd guillaume_vie
   16  ls
   17  cd STAGE
   18  ls
   19  cd  pikachu-Breaker
   20  clear
   21  ngrok http 8000
   22  ngrok http 2525
   23  clear
   24  ngrok http 2525
   25  pip install pyngrok colorama python-dotenv
   26  clear
   27  source venv/bin/activate
   28  ngrok http 2525
   29  clear
   30  ngrok http 2525
   31  clear
   32  curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloudflare-archive-keyring.gpg
   33  echo "deb [signed-by=/usr/share/keyrings/cloudflare-archive-keyring.gpg] https://pkg.cloudflare.com/cloudflare/ jammy main" | sudo tee /etc/apt/sources.list.d/cloudflare.list
   34  sudo apt-get update && sudo apt-get install cloudflared
   35  sudo rm /etc/apt/sources.list.d/cloudflare.list
   36  echo "deb [signed-by=/usr/share/keyrings/cloudflare-archive-keyring.gpg] https://pkg.cloudflare.com/cloudflare/ noble main" | sudo tee /etc/apt/sources.list.d/cloudflare.list
   37  sudo apt-get update
   38  sudo rm /etc/apt/sources.list.d/cloudflare.list
   39  sudo wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -O /usr/local/bin/cloudflared
   40  sudo chmod +x /usr/local/bin/cloudflared
   41  cloudflared --version
   42  cloudflared tunnel --url http://localhost:2525
   43  clear
   44  history