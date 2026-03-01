# Mermaid
## 記載例
フローチャートを記載するときはflowchartとgraphの2つのキーワードをを使うが  
graphは古い書き方なので、対応していないキーワードがある。  
古い環境で使う場合でない限り、flowchartを使う。

```
flowchart TD;
    %% コメントは記載しても図表に記載されない
    %% Mermaidで解釈できない文字列があるとsyntaxerrorとなって図解されない
    %% コメントは1行コメントのみある。既存行の後ろに追記できない
    A[学習開始] --> B{PowerShellとBat};
    B -->|得意| C[効率化完了];
    B -->|苦手| D[地道にコードを書く];
```

```mermaid
flowchart TD;
    %% コメントは記載しても図表に記載されない
    %% Mermaidで解釈できない文字列があるとsyntaxerrorとなって図解されない
    %% コメントは1行コメントのみある。既存行の後ろに追記できない
    A[学習開始] --> B{PowerShellとBat};
    B -->|得意| C[効率化完了];
    B -->|苦手| D[地道にコードを書く];
```

フローチャートを使ってDFDを記載する場合は以下のように記載する。  
各図形の定義とフローを別々に記載するとわかりやすい

```
flowchart LR;
    enter>入店 データストア];
    consider((検討 プロセス));
    order((注文 プロセス));
    confirm((材料有無 プロセス));
    cook((調理 プロセス));
    serve[料理提供 外部エンティティ];
    
    enter --> consider;
    consider --> order;
    order --> confirm;
    confirm -- 無し --> consider;
    confirm -- 有り --> cook;
    cook --> serve;
```

```mmd
flowchart LR;
    enter>入店 データストア];
    consider((検討 プロセス));
    order((注文 プロセス));
    confirm((材料有無 プロセス));
    cook((調理 プロセス));
    serve[料理提供 外部エンティティ];
    
    enter --> consider;
    consider --> order;
    order --> confirm;
    confirm -- 無し --> consider;
    confirm -- 有り --> cook;
    cook --> serve;
```

## フローチャート書き方例

