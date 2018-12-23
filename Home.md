## PHP Async non blocking I/O Socket Server

### installation howto

on  Debian Jessie (8.x)

#### install  php7.2
```
wget -O - https://git.io/fpDRd | bash
```

#### install composer
```
wget -O composer-install.sh "https://git.io/fhJaj" && sh composer-install.sh
```
#### without composer installation
use the preInstalled script-packkage  from [" 	preInstalled_Source/phpSocketServer_preInstalled.tar.gz"](https://github.com/AysadKozanoglu/socket/raw/master/preInstalled_Source/phpSocketServer_preInstalled.tar.gz) after clone the repo

```
wget -O phpSocketServer_preInstalled.tar.gz https://git.io/fhJwn
tar zxvf phpSocketServer_preInstalled.tar.gz
cd socket/vendor/

#start socket server
php server.php
```


#### with composer install php socket server / client
```
git clone https://github.com/AysadKozanoglu/socket.git
cd socket
composer install
```

#### Start Socket Server
set serverip port and mode to your usage

##### server.php Script 
<pre>
cd vendor
vim server.php
</pre>
```
<?php

require_once __DIR__ . '/autoload.php';
use Dazzle\Loop\Model\SelectLoop;
use Dazzle\Loop\Loop;
use Dazzle\Socket\Socket;
use Dazzle\Socket\SocketInterface;
use Dazzle\Socket\SocketListener;
$loop = new Loop(new SelectLoop);


# do not use this on public internet
# Or if you want to listen on 0.0.0.0 then 
# implement your own client Auth (ip based check or whatelse)
$serverip="0.0.0.0";

# server port
$port=2080;

#Server Mode
$mode = 'server';
// $mode = 'client';

if ($mode === 'server')
{

    $server = new SocketListener('tcp://'. $serverip . ':'. $port, $loop);

    $server->on('connect', function($server, SocketInterface $client) {
        printf("New connection #%s from %s!\n", $res = $client->getResourceId(), $client->getLocalAddress());
        $client->on('data', function($client, $data) use(&$buffer) {
            printf("Received message=\"%s\"\n", $data);
        });
        $client->on('close', function() use($res) {
            printf("Closed connection #$res\n");
        });
    });
    $server->start();
}


# only for testing
if ($mode === 'client')
{
    $socket = new Socket('tcp://127.0.0.1:2080', $loop);
    $socket->on('close', function() use($loop) {
        printf("Server has closed the connection!\n");
        $loop->stop();
    });
    $loop->addPeriodicTimer(1, function() use($socket) {
        $socket->write('Hello World!');
    });
}
$loop->start();

```

#### Start Socket Server
```
php server.php
```


####  client to stream data to Socket Server
examples 
with nc on shell
```
nc <serverip> port
nc 192.168.1.100 2080
```
now you can type anything 

OR 

pipe data from log files to Socket Server
```
tail -f /var/log/*.log | nc <serverip> port
```