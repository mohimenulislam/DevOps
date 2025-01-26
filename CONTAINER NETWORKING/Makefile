run:
	@echo "NETWORK NAMESPACE INSPECTING"
	@echo "============Starting the script============"

	@echo "Show the available network interfaces on the system"
	ip link list

	@echo "See the loopback interface"
	ifconfig lo

	@echo "See the eth0 interface"
	ifconfig eth0

	@echo "Routing table defines the network traffic from source to destination"
	route -n

	@echo "IP Table configuring packet filter rules in the Linux kernel's Net filter framework"
	iptables -L

	@echo "Create a custom network namespace"
	ip netns add ns0

	@echo "Show the network namespace"
	ip netns list

	@echo "Enter the network namespace ns0 and show the network interfaces"
	ip netns exec ns0 ip link list

	@echo "Delete the network namespace"
	ip netns del ns0

	@echo "===========Script ended successfully============="
	