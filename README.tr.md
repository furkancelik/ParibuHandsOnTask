# Paribu Hub Solidity Practicum — Hands-on Görevleri

[English](README.md) · **Türkçe**

Patika.dev × Paribu Hub Akıllı Sözleşme & Solidity Practicum'un hands-on görevleri için Solidity dosyaları: Counter, EtherStore, ToDoList, CrowdFund.

> **Durum:** Arşivlendi. 2023 tarihli bootcamp ödevi; kayıt için duruyor, artık geliştirilmiyor.

Bu dosyaları 14 Ocak 2023'te Patika.dev × Paribu Hub practicum'u için commit'ledim. Burada yalnız `Counter` yeni. `ToDoList` ve `CrowdFund`, birkaç ay önce [Akbank Web3 Practicum](https://github.com/furkancelik/AkbankWeb3PracticumHandsOnTask) için yazdığım dosyaların aynısı. `EtherStore/EtherStore.sol` ise aslında bir EtherStore değil, `FeeCollector` sözleşmesi içeriyor. Repoda derleme düzeni, dağıtım ya da test yok.

## Sözleşmeler

- `Counter/Counter.sol` — herkese açık bir sayaç üzerinde `inc`, `dec` ve `get`.
- `EtherStore/EtherStore.sol` — `FeeCollector` sözleşmesi: ETH alır, bakiyeyi bir sayaçta tutar; yalnız sahibi para çekebilir.
- `ToDoList/TodoList.sol` — herkesin ortak kullandığı tek liste: `create`, `updateText`, `get`, `toggleCompleted`.
- `CrowdFund/CrowdFund.sol` + `IERC20.sol` — küçük bir test token'ıyla ERC-20 kitle fonlaması. Akbank sürümünün aynısı; hatalı `claim` de dahil (kampanya sahibine yalnız kendi katkısını öder, `refund` yok).

## Yerelde çalıştırma

Bir dosyayı [Remix](https://remix.ethereum.org)'te aç, 0.8.x bir derleyici seç ve derle. `CrowdFund.sol`, `IERC20.sol` ve `EtherStore.sol`'de bazı satırlar ortasından bölünmüş (bir string ya da yorum bir sonraki satırda devam ediyor); bu dosyalar o satırlar birleştirilene kadar derlenmez.

## İlgili projeler

- [AkbankWeb3PracticumHandsOnTask](https://github.com/furkancelik/AkbankWeb3PracticumHandsOnTask) — TodoList ve CrowdFund'un geldiği Akbank Web3 Practicum görevleri (2022)
