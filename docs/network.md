# How traffic reaches the data

Status: described on 31 December 2026. The private design below is drawn, not built.

## Today

Every service has a public address. What protects the data is who you are, not where you are.

```mermaid
flowchart LR
  laptop["Laptop"]
  subgraph azure ["Azure, North Europe"]
    workspace["Databricks workspace<br/>exists only while a lab runs"]
    lake[("Lake account<br/>shared key off, no public blobs")]
    vault["Key Vault<br/>Azure roles only"]
  end
  laptop -- "internet, TLS, Entra ID" --> workspace
  laptop -- "internet, TLS, Entra ID" --> lake
  laptop -- "internet, TLS, Entra ID" --> vault
  workspace -- "as its managed identity" --> lake
```

A stolen sign-in would work from anywhere. That is the risk this design accepts.

## With private endpoints

A private endpoint gives a service an address inside your own network. On its own it adds a private
door and leaves the public one open: closing public access is a second, separate setting.

```mermaid
flowchart LR
  office["Office network"] -- "VPN or ExpressRoute" --> vnet
  subgraph azure ["Azure, North Europe"]
    subgraph vnet ["Virtual network"]
      pe_ws["Private endpoint: workspace"]
      pe_lake["Private endpoint: lake"]
      pe_vault["Private endpoint: vault"]
      dns["Private DNS zones"]
    end
    workspace["Databricks workspace<br/>public access off"]
    lake[("Lake account<br/>public access off")]
    vault["Key Vault<br/>public access off"]
    serverless["Databricks serverless compute"]
  end
  internet["Internet"] -. refused .-> workspace
  internet -. refused .-> lake
  internet -. refused .-> vault
  pe_ws --> workspace
  pe_lake --> lake
  pe_vault --> vault
  serverless -- "its own private endpoint" --> lake
```

Databricks has three separate private paths: people coming in, serverless compute going out to
your storage, and classic compute talking to the control plane. Each is switched on by itself.

## Why it isn't built here

- It needs a virtual network, private DNS zones and a way into that network from a laptop. Each
  bills or needs upkeep while it exists.
- GitHub's own runners sit on the internet, so CI would need runners inside the network.
- The data is public or invented. In a bank it is neither, and this design would be the default.

## Sources

Microsoft: [what is a private endpoint](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)
and [Private Link for Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link),
read on 31 December 2026.
