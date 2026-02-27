# Monitorar n8n
journalctl -u n8n-main -u n8n-worker -f

systemctl start n8n-main 

vim /etc/systemd/system/n8n-worker.service 
vim /etc/systemd/system/n8n-main.service 

vim /etc/nginx/sites-available/n8n 

sudo ln -s /etc/nginx/sites-available/plano /etc/nginx/sites-enabled/plano

sudo -u postgres psql 

# SSH PERSISTENTE
ssh -o ServerAliveInterval=30 -o ServerAliveCountMax=6 USUARIO@IP

journalctl -u baileys-api -f 
systemctl daemon-reload 
# usuario comum com privilegios de root em um certo diretorio
sudo chown -R bragaus:bragaus /caminho/do/diretorio
sudo chmod -R u+rwx /caminho/do/diretorio
