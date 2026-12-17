```mermaid
flowchart TD
    subgraph Phase1["第一段階：動く土台づくり（Blender）"]
        A["1. モデリング：素体・髪・衣装・小物"] --> B["2. リギング：ボーン配置・親子付け"]
        B --> C["3. スキニング：ウェイトペイント調整"]
    end

    subgraph Phase2["第二段階：見た目と表情の完成（Blender）"]
        D["4. UV展開 & テクスチャペイント：ベースカラー・質感・陰影"] --> E["5. シェイプキー作成：あいうえお・まばたき・喜怒哀楽"]
        E --> F["6. 法線・陰影の仕上げ：顔の法線調整・前髪の落ち影"]
    end

    subgraph Phase3["第三段階：出力・VRM化（Blender → Unity）"]
        G["7. FBXエクスポート：Selected Objects / Add Leaf Bones OFF"] --> H["8. Unityへインポート：UniVRM / unity-overwriter"]
        H --> I["9. リグ & マテリアル設定：Humanoid / MToon / Render Queue"]
        I --> J["10. 初回VRM出力：メタデータ・許諾設定・サムネイル"]
        J --> K["11. SpringBone & Collider設定：揺れもの・貫通対策"]
        K --> L["12. BlendShape & LookAt設定：表情割り当て・目線可動範囲"]
        L --> M["13. 最終VRMエクスポート"]
    end

    subgraph Phase4["動作確認・ブラッシュアップ"]
        N["14. 外部アプリで動作確認：3tene / VRMLiveViewer など"]
        O{"修正が必要？"}
    end

    C --> D
    F --> G
    M --> N
    N --> O
    O -- "いいえ（完成）" --> P(["完成・公開 / 活用"])
    O -- "はい（形状・ウェイト・表情の修正）" --> Q["Blenderで該当箇所を修正"]
    Q --> G

    classDef phase1 fill:#e8f0fe,stroke:#4285f4,stroke-width:1.5px,color:#1a1a1a
    classDef phase2 fill:#fef7e0,stroke:#f9ab00,stroke-width:1.5px,color:#1a1a1a
    classDef phase3 fill:#e6f4ea,stroke:#34a853,stroke-width:1.5px,color:#1a1a1a
    classDef check fill:#fce8e6,stroke:#ea4335,stroke-width:1.5px,color:#1a1a1a

    class A,B,C phase1
    class D,E,F phase2
    class G,H,I,J,K,L,M phase3
    class N,O,Q check
```
