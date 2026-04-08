import scapy.all as scapy
from colorama import Fore, Style, init
import socket
import time

# Initialize Colorama for cross-platform colored output
init()

def get_service_name(port):
    """Translates port numbers to common service names."""
    services = {
        21: "FTP", 
        22: "SSH", 
        80: "HTTP", 
        443: "HTTPS", 
        445: "SMB", 
        135: "RPC",
        3306: "MySQL", 
        3389: "RDP",
        8080: "HTTP-Proxy"
    }
    return services.get(port, "Unknown Service")

def port_scan(target_ip):
    """Scans for open ports on a specific target IP."""
    common_ports = [21, 22, 80, 135, 139, 443, 445, 3306, 3389, 8080]
    print(f"  {Fore.MAGENTA}[*] Port Scanning on {target_ip}...{Style.RESET_ALL}")
    
    found_ports = 0
    for port in common_ports:
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        socket.setdefaulttimeout(0.3)
        
        result = s.connect_ex((target_ip, port))
        if result == 0:
            service = get_service_name(port)
            print(f"      {Fore.YELLOW}[!] PORT {port} OPEN --> {service}{Style.RESET_ALL}")
            found_ports += 1
        s.close()
    
    if found_ports == 0:
        print(f"      {Fore.WHITE}[-] No common ports discovered.{Style.RESET_ALL}")

def network_scanner(ip_range):
    """Discovers devices on the network using ARP requests."""
    print(f"\n{Fore.RED}" + "="*60)
    print("      GHOST ULTIMATE NETWORK & PORT SCANNER")
    print("="*60 + f"{Style.RESET_ALL}")
    
    print(f"{Fore.YELLOW}[!] Scanning Network: {ip_range}{Style.RESET_ALL}")
    
    # Create ARP Request packet
    arp_request = scapy.ARP(pdst=ip_range)
    broadcast = scapy.Ether(dst="ff:ff:ff:ff:ff:ff")
    combined_packet = broadcast/arp_request
    
    # Send and receive packets
    answered_list = scapy.srp(combined_packet, timeout=2, verbose=False)[0]

    print(f"{Fore.GREEN}[+] Success: {len(answered_list)} devices detected.{Style.RESET_ALL}\n")

    for device in answered_list:
        ip = device[1].psrc
        mac = device[1].hwsrc
        
        print(f"{Fore.RED}[TARGET]{Style.RESET_ALL} {Fore.CYAN}IP: {ip}{Style.RESET_ALL} | MAC: {mac}")
        print(f"  {Fore.BLUE}[>] Initializing Deep Analysis...{Style.RESET_ALL}")
        time.sleep(0.1)
        
        port_scan(ip)
        print("-" * 45)

if __name__ == "__main__":
    # Standard home network range
    target_range = "192.168.1.1/24"
    try:
        network_scanner(target_range)
    except KeyboardInterrupt:
        print(f"\n{Fore.YELLOW}[!] Scanner shut down by user.{Style.RESET_ALL}")
        # Ghost-Network-Scanner
