```swift
protocol OperationMethod {
    func op() -> String
}

class OperationAdd: OperationMethod {
    func op() -> String {
        return "+"
    }
}

class OperationSub: OperationMethod {
    func op() -> String {
        return "-"
    }
}

class OperationMul: OperationMethod {
    func op() -> String {
        return "*"
    }
}

class OperationDiv: OperationMethod {
    func op() -> String {
        return "/"
    }
}

enum OperationType {
    case add, sub, mul, div
}

class OperationFactory {
    func operation(type: OperationType) -> OperationMethod {
        switch type {
        case .add:
            return OperationAdd()
        case .sub:
            return OperationSub()
        case .div:
            return OperationDiv()
        case .mul:
            return OperationMul()
        }
    }
}
```