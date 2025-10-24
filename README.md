## Add NFT Ticketing Smart Contract for EntryForSTXTracks

## Summary
This  Clarity smart contract that implements NFT-based event ticketing on the Stacks blockchain.  
The contract allows event organizers to mint tickets, sell them, transfer ownership, and issue refunds if an event is cancelled.

## Key Features
- Defines a non-fungible token `codeentry-ticket`
- Allows the contract owner to create events with metadata (name, date, price, capacity)
- Enables users to purchase, own, and transfer NFT tickets
- Supports event cancellation and STX refunds to ticket holders
- Includes validation checks and error handling for secure operation

## Main Functions
- `mint-ticket`: Create a new event and ticket type  
- `update-event-details`: Update event info before sales start  
- `purchase-ticket`: Buy a ticket  
- `transfer-ticket`: Transfer ownership  
- `cancel-event`: Cancel an event  
- `refund-ticket`: Refund ticket holders after cancellation  
- `get-ticket-owner`: Read ticket owner  
- `get-ticket-metadata`: Read event metadata  

## Next Steps
- Add Clarinet tests for purchase, transfer, and refund logic  
- Integrate with a frontend DApp for ticket management  
- Review for gas efficiency and logic consistency  

## License
SPDX-License-Identifier: MIT
