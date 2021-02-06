## Установка redis
1. sudo apt install redis-server
2. sudo vim /etc/redis/redis.conf
set opion: supervised systemd
3. sudo systemctl restart redis.service
4. убеждаемся, что все ок:
sudo systemctl status redis
redis-cli
> ping
Output: PONG
