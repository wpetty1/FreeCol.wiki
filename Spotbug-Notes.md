
SpotBugs Fixes:

Suspicious comparison of Integer references in net.sf.freecol.common.model.Limit.evaluate(Integer, Integer)[Scariest(1), High confidence] 
//case EQ: return lhs == rhs;
//integer comparison, change to .equals

Suspicious comparison of Integer references in net.sf.freecol.common.option.RangeOption.getValueRank()[Scariest(1), High confidence]
//if (i == getValue()) return rank;
//integer comparison, change to .equals

Suspicious comparison of Integer references in net.sf.freecol.common.option.SelectOption.setValue(Integer)[Scariest(1), High confidence]
//if (i == value) { // Found a valid selection
//integer comparison, change to .equals

Incorrect lazy initialization and update of static field net.sf.freecol.common.io.FreeColDirectories.autosaveDirectory in net.sf.freecol.common.io.FreeColDirectories.deriveAutosaveDirectory()[Scary(8), Normal confidence]
//