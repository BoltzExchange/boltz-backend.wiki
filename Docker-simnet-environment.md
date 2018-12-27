To use the [simnet Docker image](https://cloud.docker.com/u/boltz/repository/docker/boltz/simnet) for other purposes than running the integration tests execute `npm run docker:start`. This command will create a new container with a prepared simnet environment.

When you are done run `npm run docker:stop` to stop and remove the container.

To use the nodes in the container with `boltz-backend` use a configuration similar to this one:

```
[[currencies]]
  symbol = "BTC"
  network = "bitcoinSimnet"

  [currencies.chain]
    host = "127.0.0.1"
    port = 18556
    certpath = "docker/simnet/data/certs/btcd/rpc.cert"
    rpcuser = "user"
    rpcpass = "user"

  [currencies.lnd]
    host = "127.0.0.1"
    port = 10009
    certpath = "docker/simnet/data/certs/lnd/tls.cert"
    macaroonpath = "docker/simnet/data/macaroons/admin.macaroon"

[[currencies]]
  symbol = "LTC"
  network = "litecoinSimnet"

  [currencies.chain]
    host = "127.0.0.1"
    port = 19556
    certpath = "docker/simnet/data/certs/btcd/rpc.cert"
    rpcuser = "user"
    rpcpass = "user"

  [currencies.lnd]
    host = "127.0.0.1"
    port = 11009
    certpath = "docker/simnet/data/certs/lnd/tls.cert"
    macaroonpath = "docker/simnet/data/macaroons/admin.macaroon"
```

It is really handy to have the executables of `boltz-backend` and some aliases to control the nodes in the container in your path. Therefore it is recommended to add this to your `.bashrc`:  

```
# Boltz Docker simnet
boltzDir="/home/michael/Git/JavaScript/boltz-backend"
boltzDataDir="$boltzDir/docker/simnet/data/"

btcdCert="$boltzDataDir/certs/btcd/rpc.cert"

alias btcctl-sim='btcctl --rpcserver=127.0.0.1:18556 --rpccert=$btcdCert --rpcuser=user --rpcpass=user'
alias ltcctl-sim='ltcctl --rpcserver=127.0.0.1:19556 --rpccert=$btcdCert --rpcuser=user --rpcpass=user'

lndCert="$boltzDataDir/certs/lnd/tls.cert"
lndMacaroon="$boltzDataDir/macaroons/admin.macaroon"

alias lnclibtc='lncli --rpcserver=127.0.0.1:10009 --tlscertpath=$lndCert --macaroonpath=$lndMacaroon'
alias lnclibtc2='lncli --rpcserver=127.0.0.1:10010 --tlscertpath=$lndCert --macaroonpath=$lndMacaroon'

alias lncliltc='lncli --rpcserver=127.0.0.1:11009 --tlscertpath=$lndCert --macaroonpath=$lndMacaroon'
alias lncliltc2='lncli --rpcserver=127.0.0.1:11010 --tlscertpath=$lndCert --macaroonpath=$lndMacaroon'

# Add the boltz-backend executables to the path
export PATH="$boltzDir/bin:$PATH"
```