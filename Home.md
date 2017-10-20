# わかったこと
* Node の範囲は、MagneticView で制約される
* 再表示は、MagneticView 自体を再作成しないとダメ
* y 座標は下から上へ
* Node の到達点は magnetic.magneticField.position
* Node の位置は node.position
* Node を動かないようにするには node.physicsBody?.isDynamic = false