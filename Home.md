# わかったこと
* Node の範囲は、MagneticView で制約される
* 再表示は、MagneticView 自体を再作成しないとダメ
* y 座標は下から上へ
* Node の到達点は magnetic.magneticField.position (ここに向かって動く)
* Node の位置は node.position
* Node を動かないようにするには node.physicsBody?.isDynamic = false
* magnetic.addChild 内で child の位置調整をしているので、意図した位置に置くには addChild のあとで設定する
* magnetic.physicsWorld.speed で addChild したもののアニメーション速度の調整ができるが、すべてのアニメーションに影響してしまう
* Node の生成時に radius を渡すが、init 内で +2 して使っているので、frame.size 値は radius 値ではない (radius = CGFloat(Int(withMainCategory.frame.width / 2) - 1) とした)