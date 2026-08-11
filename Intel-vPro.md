ASRock IMB-1249-WV Mini-ITX Motherboard

# Intel vPro / AMT Configuration Guide

## Overview

This guide explains how to enable Intel vPro and Intel Active Management Technology (Intel AMT) on the ASRock IMB-1249-WV Mini-ITX motherboard.

Intel vPro / AMT remote management requires the following:

- An Intel vPro-capable processor
- Intel Management Engine (Intel ME) firmware
- BIOS support for Intel AMT
- An Intel AMT-compatible network controller

## Network Port Requirements

For AMT remote management, connect the network cable to the LAN port that is supported by Intel AMT.

Example configuration:

| Port | Controller | AMT / vPro Support |
| --- | --- | --- |
| LAN1 | Intel I219LM | Supported |
| LAN2 | Intel I226V | Standard 2.5 Gb Ethernet only |

## 1. Enter BIOS Setup

Power on the system. During boot, repeatedly press `DEL` to enter BIOS Setup.

## 2. Open Intel AMT Configuration

Navigate to:

```text
Advanced
  -> AMT Configuration
```

Select the `MEBx` option.

If Intel AMT has already been configured and you want to start over, enable `Unconfigure ME` to reset the current AMT configuration.

![MEBX](https://raw.githubusercontent.com/primecoin/primea/main/VPRO/IMB-1249-WV/BIOS/BIOS_MEBX.png)

## 3. Log In to MEBx

When prompted, enter the default password:

```text
admin
```

![admin](https://raw.githubusercontent.com/primecoin/primea/main/VPRO/IMB-1249-WV/BIOS/admin.jpg)

You will be asked to create a new password. The new password must meet Intel MEBx complexity requirements. Use at least 8 characters and include uppercase letters, lowercase letters, numbers, and special characters.

![Newpassword](https://raw.githubusercontent.com/primecoin/primea/main/VPRO/IMB-1249-WV/BIOS/Newpassword.jpg)

## 4. Open Intel AMT Settings

Select:

```text
Intel(R) AMT Configuration
```

![Intel(R)AMTConfiguration.jpg](https://raw.githubusercontent.com/primecoin/primea/main/VPRO/IMB-1249-WV/BIOS/Intel(R)AMTConfiguration.jpg)

## 5. Configure Network Settings

Navigate to:

```text
Network Setup
  -> TCP/IP Settings
```

![NetworkSetup](https://raw.githubusercontent.com/primecoin/primea/main/VPRO/IMB-1249-WV/BIOS/Network%20Setup.jpg)

Set `DHCP Mode` to:

```text
Disabled
```

This allows you to manually assign a static AMT management address.

![DHCP](https://raw.githubusercontent.com/primecoin/primea/main/VPRO/IMB-1249-WV/BIOS/DHCP.jpg)

Then configure the static IP address, subnet mask, gateway, and DNS settings according to your network.

![ip](https://raw.githubusercontent.com/primecoin/primea/main/VPRO/IMB-1249-WV/BIOS/ip.jpg)

## 6. Activate Network Access

Return to the previous menu and set:

```text
Network Access State -> Network Active
```

This enables AMT network access so the system can be managed remotely.

![NetworkAccess](https://raw.githubusercontent.com/primecoin/primea/main/VPRO/IMB-1249-WV/BIOS/Network%20Access.jpg)

## 7. Configure User Consent

Return to the previous menu and navigate to:

```text
User Consent
  -> User Opt-in
```

Set `User Opt-in` to:

```text
NONE
```

`User Opt-in` controls whether a local user must approve certain remote AMT operations, such as remote KVM or redirection sessions. When user consent is enabled, the remote operator may need to enter a consent code that is displayed on the local machine before the session can continue.

Setting `User Opt-in` to `NONE` disables this local consent requirement. This is useful for unattended or headless systems where nobody is physically present to read and provide the consent code.

For a personal lab, trusted LAN, or dedicated remote management environment, `NONE` is often convenient. For shared, office, or less trusted environments, requiring user consent is more secure because it prevents remote console access from starting silently. Choose this setting based on your security requirements.

![UserOpt-in](https://raw.githubusercontent.com/primecoin/primea/main/VPRO/IMB-1249-WV/BIOS/User%20Opt-in.jpg)

## Important Note About Remote KVM

Intel MEBx configuration cannot be modified through a remote AMT KVM session.

If you see the following message:

```text
Configuration locked during remote AMT session
```

This is expected behavior. MEBx configuration must be completed locally using a physical keyboard.

## Managing the System with MeshCommander

After Intel AMT has been configured, you can use MeshCommander to connect to and manage the system remotely.

Open MeshCommander and add the target system by selecting either `Add Computer` or `Scan`.

When adding the system, enter the AMT IP address and connection settings. Use the Intel AMT password that you created earlier in MEBx.

![MeshCommander](https://raw.githubusercontent.com/primecoin/primea/main/VPRO/MeshCommander/MeshCommander.png)

After the system has been added successfully, select `Remote Desktop`.

If MeshCommander prompts you to enable the required remote desktop or redirection features, follow the prompt and enable them. Then start the remote desktop connection.

![Remote Desktop](https://raw.githubusercontent.com/primecoin/primea/main/VPRO/MeshCommander/RemoteDesktop.png)
