# General First Steps after Rebase/Install

A set of *(possibly)* useful commands, scripts, or other info related to administration of Celestial Uprising's Operating System:

## *Tailscale*
    - Enable the tailscale daemon:

    '''sh
    sudo systemctl enable --now tailscaled
    '''
    
    - Login to your account:
    
    '''sh
    sudo tailscale login
    '''
    
    - Configure the machine's tailscale settings:
    
    '''sh
    sudo tailscale set --exit-node=${**"HOSTID"** *or* **"TAILSCALE_IP"**} --exit-node-allow-lan-access --accept-routes --accept-dns --ssh --operator=${**"ADMIN_USERNAME"**}
    '''
    
    - Set tailscale0 network to trusted within firewall
    
    '''sh
    sudo firewall-cmd --zone=trusted --add-interface=tailscale0 --permanent
    '''
    
    - Configure firewall to allow local tailscale connections (rather than going to the exit-node and back; when on same LAN)
    
    '''sh
    sudo firewall-cmd --zone=public --add-port=41641/udp --permanent
    '''
