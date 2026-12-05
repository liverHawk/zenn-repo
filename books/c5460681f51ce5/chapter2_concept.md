---
title: "コンセプト"
---

# gRPCのコンセプト

> ここでは以下のWebページを参考にしています
> [Introduction](https://grpc.io/docs/what-is-grpc/introduction/)
> [Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)
> [FAQ](https://grpc.io/docs/what-is-grpc/faq/)

## gRPCの概要

> RPCとは
> Remote Procedure Callの略で、遠隔手続き呼び出しと略される。
> 簡単に言えば、別コンピュータにあるプログラムを呼び出す方法。

:::details APIとの比較
API(Application Programming Interface)は、ソフトウェア同士が通信するための仲介として機能する、関数やプロトコル、仕様の総称である。つまり、RPCはAPIの一部と言える。そのほかに、WebSocketやRESTなどが含まれる。
:::

gRPCはRPCの考え方に基づいて設計されており、クライアント・サーバ間で関数を呼び出すリクエスト・結果を返すレスポンスを行う。