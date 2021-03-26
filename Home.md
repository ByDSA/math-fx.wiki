# math-functions - v0.0.1

## Type aliases

### Bounds

Ƭ **Bounds**: BoundsArray \| [*BoundsObject*](../wiki/Home#boundsobject) \| *string*

Defined in: [Bounds.ts:18](https://github.com/ByDSA/math-functions/blob/846d432/src/Bounds.ts#L18)

___

### BoundsObject

Ƭ **BoundsObject**: *object*

#### Type declaration:

Name | Type |
:------ | :------ |
`a` | *number* |
`aBound` | BoundType |
`b` | *number* |
`bBound` | BoundType |

Defined in: [Bounds.ts:9](https://github.com/ByDSA/math-functions/blob/846d432/src/Bounds.ts#L9)

___

### Func

Ƭ **Func**: (...`vars`: *number*[]) => *number* \| *undefined*

#### Type declaration:

▸ (...`vars`: *number*[]): *number* \| *undefined*

#### Parameters:

Name | Type |
:------ | :------ |
`...vars` | *number*[] |

**Returns:** *number* \| *undefined*

Defined in: [Func.ts:2](https://github.com/ByDSA/math-functions/blob/846d432/src/Func.ts#L2)

## Functions

### getBoundsObject

▸ **getBoundsObject**(`bounds`: [*Bounds*](../wiki/Home#bounds)): [*BoundsObject*](../wiki/Home#boundsobject) \| *null*

#### Parameters:

Name | Type |
:------ | :------ |
`bounds` | [*Bounds*](../wiki/Home#bounds) |

**Returns:** [*BoundsObject*](../wiki/Home#boundsobject) \| *null*

Defined in: [Bounds.ts:62](https://github.com/ByDSA/math-functions/blob/846d432/src/Bounds.ts#L62)

___

### polynomial

▸ **polynomial**(...`coeffs`: *number*[]): [*Func*](../wiki/Home#func)

#### Parameters:

Name | Type |
:------ | :------ |
`...coeffs` | *number*[] |

**Returns:** [*Func*](../wiki/Home#func)

Defined in: [Polynomial.ts:3](https://github.com/ByDSA/math-functions/blob/846d432/src/Polynomial.ts#L3)
