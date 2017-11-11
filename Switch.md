## Rest API

    curl http://192.168.1.210/Status
    curl -X PUT http://192.168.1.210/ChangeLine?line=1'&'state=1
    curl -X PUT http://192.168.1.210/SetLinkedSwitch?line=1'&'linkedaddress=192.168.1.210'&'linkedline=2