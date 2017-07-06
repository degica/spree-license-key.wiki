## Summary

This gem has following hooks for Spree Applications

* [OrderPopulator#check_stock_levels](https://github.com/degica/liquidus/blob/master/core/app/models/spree/order_populator.rb#L55)
* [Order#finalize!](https://github.com/degica/liquidus/blob/master/core/app/models/spree/order.rb#L383)
* state transition of Shipment

## [OrderPopulator#check_stock_levels](https://github.com/degica/liquidus/blob/master/core/app/models/spree/order_populator.rb#L55)

This checks stocks of license keys for the `Variant` when user tries to pick up an item.

-> [Variant#on_hand(_with_electronic_delivery)](https://github.com/degica/spree-license-key/blob/master/app/models/spree/variant_decorator.rb#L17)

```ruby
  def on_hand_with_electronic_delivery
    if electronic_delivery?
      license_key_populator.on_hand
    else
      on_hand_without_electronic_delivery
    end
  end
  alias_method_chain :on_hand, :electronic_delivery
```

-> [DefaultLicenseKeyPopulator#on_hand](https://github.com/degica/spree-license-key/blob/master/app/models/spree/default_license_key_populator.rb#L17)

```ruby
    def on_hand
      return Float::INFINITY unless variant.electronic_delivery_keys.to_i > 0
      license_key_types.map { |type| count_available(type) }.min
    end

    private

    def count_available(license_key_type)
      relation = license_key_type ? license_key_type.available : Spree::LicenseKey.available.where(license_key_type_id: nil)
      relation.where(variant_id: variant.try(:id)).count
    end
```

## [Order#finalize!](https://github.com/degica/liquidus/blob/master/core/app/models/spree/order.rb#L383)

This creates an `InventoryUnit` and a `Shipment` for the order and variants when user paid.

```ruby
def finalize!
      touch :completed_at
      InventoryUnit.assign_opening_inventory(self)
      ...
end
```

-> [InventoryUnit.assign_opening_inventory](https://github.com/degica/liquidus/blob/master/core/app/models/spree/inventory_unit.rb#L37)

```ruby
    def self.assign_opening_inventory(order)
      return [] unless order.completed?

      #increase inventory to meet initial requirements
      order.line_items.each do |line_item|
        increase(order, line_item.variant, line_item.quantity)
      end
    end
```

-> [InventoryUnit#increase_with_electronic_shipments](https://github.com/degica/spree-license-key/blob/master/app/models/spree/inventory_unit_decorator.rb#L18) -> InventoryUnit#create_electronic_units

```ruby
    def increase_with_electronic_shipments(order, variant, quantity)
      if variant.electronic_delivery?
        # Simplified from spree-core: no tracking levels and always
        # create inventory units for electronic variants
        create_electronic_units(order, variant, quantity)
      else
        increase_without_electronic_shipments(order, variant, quantity)
      end
    end
    alias_method_chain :increase, :electronic_shipments

    private

    # paraphrased from spree-core (create_units), with changes to assign
    # inventory units to electronic shipment or create new electronic shipment
    def create_electronic_units(order, variant, quantity)
      shipment = order.shipments.electronic.first

      inventory_units = quantity.times.map do
        order.inventory_units.create( { variant: variant, state: "sold", shipment: shipment }, without_protection: true)
      end

      # create new shipment if none existed and assign inventory units
      order.shipments.electronic.create!(inventory_units: inventory_units) if shipment.nil?
    end
```

### State Transition of Shipment

When the shipment becomes `shipped`, license keys are assigned to the inventory unit and mail is delivered. This gem has two observer to trigger this event.

### [PaymentObserver](https://github.com/degica/spree-license-key/blob/master/app/models/spree/payment_observer.rb) and [OrderObserver](https://github.com/degica/spree-license-key/blob/master/app/models/spree/order_observer.rb)

Both observers call `after_finalize!` when everything is ready.

OrderObserver#after_transition
```ruby
  def after_transition(order, transition)
    if transition.to == "complete" && order.paid?
      order.after_finalize!
    end
  end
```

PaymentObserver#after_transition
```ruby
  def after_transition(payment, transition)
    if transition.to == 'completed'
      payment.order.after_finalize!
    end
  end
```

-> [Order#after_finalize!](https://github.com/degica/spree-license-key/blob/master/app/models/spree/order_decorator.rb#L27)

```ruby
  def after_finalize!
    electronic_shipments.each do |shipment|
      shipment.delay.asynchronous_ship! if shipment.can_ship?
    end
  end
```

### [ShipmentObserver](https://github.com/degica/spree-license-key/blob/master/app/models/spree/shipment_observer.rb)

```ruby
  def before_transition(shipment, transition)
    if transition.to == "shipped" && shipment.electronic?
      shipment.electronic_delivery!
    end
  end
```

-> [Shipment#electronic_delivery!
](https://github.com/degica/spree-license-key/blob/master/app/models/spree/shipment_decorator.rb#L9)

```ruby
  def electronic_delivery!
    inventory_units.each do |inventory_unit|
      if inventory_unit.license_keys.empty? && inventory_unit.has_electronic_delivery_keys?
        inventory_unit.populate_license_keys
        inventory_unit.reload
      end
    end
  end
```
-> [InventoryUnit#populate_license_keys](https://github.com/degica/spree-license-key/blob/master/app/models/spree/inventory_unit_decorator.rb#L9)

```ruby
  def populate_license_keys
    license_key_populator.populate(self, electronic_delivery_keys)
  end
```

->[LicenseKeyPopulator#populate](https://github.com/degica/spree-license-key/blob/master/app/models/spree/license_key_populator.rb#L13)

```ruby
    def populate(inventory_unit, quantity)
      ActiveRecord::Base.transaction do
        license_key_types.each do |license_key_type|
          if keys = get_available_keys(inventory_unit, quantity, license_key_type)
            success(inventory_unit, license_key_type)
            assign_keys!(keys, inventory_unit)
          else
            failure(inventory_unit, license_key_type)
          end
        end
        LicenseKey.where(inventory_unit_id: inventory_unit.id).order('id desc').all
      end
    end
    ...
    def assign_keys!(keys, inventory_unit)
      timestamp = DateTime.now
      keys.each { |key| key.update_attributes!(inventory_unit_id: inventory_unit.id, activated_on: timestamp) }
    end
```

