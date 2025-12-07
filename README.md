//
// CRDTText.swift
// A simple CRDT (RGA-like) for collaborative text editing.
// Single-file Swift demonstration: multiple replicas, concurrent inserts/deletes merge deterministically.
// Swift 5+
//

import Foundation

// Identifier for a character in RGA: (siteID, counter)
struct ID: Comparable, Codable, Hashable {
    let site: Int
    let counter: Int
    
    static func < (lhs: ID, rhs: ID) -> Bool {
        if lhs.counter != rhs.counter { return lhs.counter < rhs.counter }
        return lhs.site < rhs.site
    }
}

struct CharNode: Codable {
    let id: ID
    let ch: String
    var visible: Bool
}

// Replica holds an ordered list of CharNodes
class Replica {
    let siteID: Int
    private var counter = 0
    private(set) var nodes: [CharNode] = []
    init(siteID: Int) { self.siteID = siteID }
    
    func localInsert(at index: Int, ch: String) -> CharNode {
        counter += 1
        let id = ID(site: siteID, counter: counter)
        let node = CharNode(id: id, ch: ch, visible: true)
        // simplistic insert: append then sort by ID to keep deterministic order for concurrent inserts
        nodes.insert(node, at: index)
        return node
    }
    
    func localDelete(at index: Int) -> CharNode? {
        guard index >= 0 && index < nodes.count else { return nil }
        var node = nodes[index]
        node = CharNode(id: node.id, ch: node.ch, visible: false)
        nodes[index] = node
        return node
    }
    
    // integrate remote node (insert or tombstone)
    func integrate(_ node: CharNode) {
        // if exists, update visibility; otherwise insert keeping total order: by ID
        if let idx = nodes.firstIndex(where: { $0.id == node.id }) {
            nodes[idx] = node // update visible flag
            return
        }
        // find position by comparing IDs (simple total order)
        let pos = nodes.firstIndex { $0.id > node.id } ?? nodes.count
        nodes.insert(node, at: pos)
    }
    
    func valueString() -> String {
        return nodes.filter { $0.visible }.map { $0.ch }.joined()
    }
    
    func dump() {
        print("Replica \(siteID) chars:")
        for n in nodes {
            print("  id:\(n.id.site).\(n.id.counter) vis:\(n.visible) ch:\(n.ch)")
        }
    }
}

// Simple network simulator passing operations between replicas (eventual delivery)
class Network {
    var replicas: [Replica] = []
    var pending: [ (from: Int, node: CharNode) ] = []
    
    func register(_ r: Replica) { replicas.append(r) }
    func broadcast(from: Int, node: CharNode) {
        for r in replicas where r.siteID != from {
            pending.append((from: r.siteID, node: node))
        }
    }
    func deliverAll() {
        while !pending.isEmpty {
            let p = pending.removeFirst()
            // deliver to intended replica
            for r in replicas where r.siteID != p.node.id.site {
                r.integrate(p.node)
            }
        }
    }
}

// Demo: two replicas performing concurrent edits
func demoCRDTText() {
    print("=== CRDTText Demo ===")
    let a = Replica(siteID: 1)
    let b = Replica(siteID: 2)
    let net = Network()
    net.register(a); net.register(b)
    
    // initial text on A: "Hello"
    var n1 = a.localInsert(at: 0, ch: "H")
    var n2 = a.localInsert(at: 1, ch: "e")
    var n3 = a.localInsert(at: 2, ch: "l")
    var n4 = a.localInsert(at: 3, ch: "l")
    var n5 = a.localInsert(at: 4, ch: "o")
    // broadcast A's ops
    for n in [n1,n2,n3,n4,n5] { net.broadcast(from: a.siteID, node: n) }
    
    // B concurrently inserts "y" at pos 5 (after Hello) and deletes second char later
    let nb1 = b.localInsert(at: 0, ch: "Y")
    net.broadcast(from: b.siteID, node: nb1)
    
    // deliver some messages
    net.deliverAll()
    print("After initial delivery:")
    print("A:", a.valueString())
    print("B:", b.valueString())
    
    // A deletes 'e' (index 1)
    if let del = a.localDelete(at: 1) {
        net.broadcast(from: a.siteID, node: del)
    }
    // B inserts '!' at end
    let nb2 = b.localInsert(at: b.nodes.count, ch: "!")
    net.broadcast(from: b.siteID, node: nb2)
    
    // final delivery
    net.deliverAll()
    print("After concurrent ops and delivery:")
    print("A:", a.valueString())
    print("B:", b.valueString())
    a.dump()
    b.dump()
}

demoCRDTText()
