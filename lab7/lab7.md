# Zoo Management System: Lab 7

---

## Exercise A1

### Business Domain Model

See [diagrams/business-domain-model.puml](diagrams/business-domain-model.puml)

---

### Stakeholders & Business Use Case Diagram

**Stakeholders:**
- **Cashier**: sells tickets to visitors
- **Visitor**: buys tickets, enters the zoo
- **Zoo Administrator**: manages animals, paddocks, assets
- **Animal Keeper**: cares for animals day-to-day
- **RFID System**: automated actor monitoring animal positions
- **Zoo Director**: receives reports, oversees operations
- **Veterinarian**: cares for animals under medical treatment

See [diagrams/business-use-case-diagram.mmd](diagrams/business-use-case-diagram.mmd)

---

### Business Activity Diagram: Animal Presence Monitoring

See [diagrams/business-activity-diagram.puml](diagrams/business-activity-diagram.puml)

---

### Business Interaction Diagram: Animal Presence Monitoring

See [diagrams/business-interaction-diagram.puml](diagrams/business-interaction-diagram.puml)

---

## Exercise A2

### Use Case Description: Sell Ticket

| Field | Content |
|---|---|
| **Use Case Name** | Sell Ticket |
| **ID** | UC-01 |
| **Primary Actor** | Cashier |
| **Secondary Actors** | Visitor, Payment System |
| **Preconditions** | Cashier is logged into the system; ticket sales are open |
| **Postconditions** | A ticket is issued, payment is recorded, ticket data is stored |
| **Trigger** | A visitor arrives at the ticket counter |

**Main Success Scenario:**

1. Cashier selects "New Ticket Sale" in the system.
2. Cashier enters visitor type (standard, student, soldier, retiree) and group size.
3. System applies applicable discount (group > 10 persons, or visitor category).
4. Cashier selects base ticket and optional attraction add-ons (reptilarium, aquarium).
5. System computes the total price.
6. System displays total price to cashier and visitor.
7. Cashier selects payment method (cash or credit card).
8. Visitor pays.
9. System records the payment and creates the ticket record.
10. System prints the ticket.

**Alternative Flows:**

- *3a. Group of more than 10:* System applies group discount on top of or instead of individual discount (whichever is greater).
- *8a. Credit card payment declined:* System notifies cashier; cashier asks visitor for another payment method; return to step 7.
- *4a. Visitor wants only reptilarium or aquarium add-on:* Cashier selects the corresponding extra ticket; system adds it to total.

---

### Use Case Description: Relocate Animal

| Field | Content |
|---|---|
| **Use Case Name** | Relocate Animal |
| **ID** | UC-02 |
| **Primary Actor** | Zoo Administrator |
| **Secondary Actors** | Animal Keeper, Veterinarian |
| **Preconditions** | Administrator is logged in; animal and target paddock exist in the system |
| **Postconditions** | Animal's location is updated; relocation event is recorded |
| **Trigger** | Administrator initiates a relocation (new animal born, bought, health reasons, etc.) |

**Main Success Scenario:**

1. Administrator selects "Relocate Animal" in the system.
2. Administrator searches for and selects the animal.
3. System displays animal's current location and status.
4. Administrator selects the target paddock.
5. System validates compatibility (species zone, paddock size, current occupants).
6. System updates the animal's default location to the target paddock.
7. System records the relocation event (animal id, from paddock, to paddock, date, reason).
8. System confirms the relocation and displays the updated record.

**Alternative Flows:**

- *5a. Paddock incompatible (wrong zone, insufficient space):* System displays a warning; administrator selects a different paddock; return to step 4.
- *2a. Animal not found:* System reports no match; administrator corrects search criteria; return to step 2.

---

### System Operations

**For Sell Ticket:**

| # | Operation | Description |
|---|---|---|
| 1 | `enterVisitorDetails(visitorType, groupSize)` | Records visitor category and party size |
| 2 | `selectTicketOptions(includeReptilarium, includeAquarium)` | Adds optional attraction tickets |
| 3 | `computeTotalPrice(): Money` | Calculates final price with discounts |
| 4 | `selectPaymentMethod(method)` | Records chosen payment method |
| 5 | `processPayment(amount): Boolean` | Validates and records the payment |
| 6 | `printTicket(): Ticket` | Generates and prints the ticket |

**For Relocate Animal:**

| # | Operation | Description |
|---|---|---|
| 1 | `selectAnimal(animalId): Animal` | Retrieves animal record |
| 2 | `selectTargetPaddock(paddockId): Paddock` | Retrieves target paddock record |
| 3 | `validateRelocation(animalId, paddockId): Boolean` | Checks species/space compatibility |
| 4 | `relocateAnimal(animalId, paddockId, reason)` | Updates animal location |
| 5 | `recordRelocationEvent(animalId, fromId, toId, date, reason)` | Persists the event for history |

---

### Operation Contracts

**Contract: `computeTotalPrice()`**

| Field | Content |
|---|---|
| **Operation** | `computeTotalPrice(): Money` |
| **Cross References** | UC-01 Sell Ticket, step 5 |
| **Preconditions** | Visitor type and group size have been entered; ticket options (base + optional attractions) have been selected |
| **Postconditions** | A total price value is computed: base ticket price is set; if visitorType ∈ {STUDENT, SOLDIER, RETIREE} then the appropriate percentage discount is applied to the base price; if groupSize > 10 then group discount is applied; if reptilarium option selected then reptilarium surcharge is added; if aquarium option selected then aquarium surcharge is added; the total is the sum of all applicable charges minus all applicable discounts |

---

**Contract: `relocateAnimal(animalId, paddockId, reason)`**

| Field | Content |
|---|---|
| **Operation** | `relocateAnimal(animalId: String, paddockId: String, reason: String): void` |
| **Cross References** | UC-02 Relocate Animal, steps 6–7 |
| **Preconditions** | An Animal instance with animalId exists and has status ≠ DEAD; a Paddock instance with paddockId exists; `validateRelocation(animalId, paddockId)` returned true |
| **Postconditions** | animal.currentPaddockId is set to paddockId (was previously a different paddockId); a new RelocationEvent instance is created, associated with the animal, recording fromPaddockId, paddockId, current date/time, and reason; daily running costs may be recomputed for affected paddocks |

---

## Exercise A3

### Sequence Diagram: Sell Ticket

See [diagrams/sequence-sell-ticket.puml](diagrams/sequence-sell-ticket.puml)

---

### Design Class Diagram: Sell Ticket

See [diagrams/design-class-diagram-sell-ticket.puml](diagrams/design-class-diagram-sell-ticket.puml)

---

## Exercise A4

### Statechart Diagram: Animal

See [diagrams/statechart-animal.puml](diagrams/statechart-animal.puml)

**State descriptions:**

| State | Meaning |
|---|---|
| **InPaddock** | Animal is in its assigned paddock: the normal operational state. Has nested Active/Resting substates tracked via RFID. |
| **InTransit** | Animal is physically being moved from one paddock to another. Location is temporarily a corridor or transport zone. |
| **UnderCare** | Animal is receiving veterinary treatment. May be in a medical facility rather than its paddock. |
| **Quarantine** | Animal has a confirmed or suspected infectious condition. Isolated from the rest of the zoo population. |
| **Dead** | Terminal state. Animal record is preserved for historical reporting but removed from active inventory and daily cost calculations. |
