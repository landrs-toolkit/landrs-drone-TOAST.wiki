### SITL
1. Clone repo, ```https://github.com/landrs-toolkit/docker4sitl.git``` 
1. Change directory, ```cd docker4sitl```
1. Build container, ```docker build -t docker4sitl src/.```
1. Run container, ```./startSITLSimulator_MACOSX.sh plane --console --map```
1. Add port for TOAST to connect to, ```output add tcpin:0.0.0.0:5761```

### TOAST
1. Clone TOAST repo, ```git clone https://github.com/landrs-toolkit/landrs-drone-TOAST.git```
1. Change directory, ```cd landrs-drone-TOAST```
1. Build container, ```docker build --no-cache --tag toast:1.0 .```
1. Run container, ```docker run --publish 8000:5000 -dit --name toaster toast:1.0```
1. Point browser at TOAST, ```http://127.0.0.1:8000```

### Run TOAST

