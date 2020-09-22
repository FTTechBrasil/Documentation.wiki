# Table of Contents

# Introduction
We will be going through on how to set your Gateway to receive the packages and forward them to [The Things Network](https://www.thethingsnetwork.org/) backend service.

# Installing Dependencies
We are going to use git to clone some packages, so be sure to install it.
```bash
apt-get install git
```
# Gateway Setup
First, while the Gateway is off, connect your mPCIe LoRaWAN card into it and check the locks to see if it's secured. Then, connect a UFL antenna according to your protocol.

If you want to configure one concentrator that isn't in the list below, you will need to know the reset and the enable pin.  
**Industrial IoT Gateway mPCIe Reset Pin:** 39  
**Industrial IoT Gateway mPCIe Enable Pin:** 45

## n-Fuse LRWCCx-MPCIE
<img src="https://www.n-fuse.co/assets/products/lrwccx/lrwccx-mpcie_w_shield_w_label_500.png" width="300"/>

## [FUTURE] RAK2247
<img src="https://cdn.shopify.com/s/files/1/0177/8784/6756/products/rak2247-2_757x.progressive.png?v=1577337163" width="300"/>

