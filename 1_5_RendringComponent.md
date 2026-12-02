Re-rendering means React executes a component again to calculate its updated UI  
A component can re-render when:
1. Its state changes.
2. Its parent component re-renders.
3. Its consumed context value changes.

React can update the affected text without recreating the entire page.  
This process involves Reconciliation.