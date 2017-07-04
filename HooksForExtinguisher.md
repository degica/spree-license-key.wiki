## Summary

This gem has following hooks for Extnguisher(Spree)

* [OrderPopulator#check_stock_levels](https://github.com/degica/liquidus/blob/master/core/app/models/spree/order_populator.rb#L55)
* [Order#finalize!](https://github.com/degica/liquidus/blob/master/core/app/models/spree/order.rb#L383)
* state transition of Shipment

## [OrderPopulator#check_stock_levels](https://github.com/degica/liquidus/blob/master/core/app/models/spree/order_populator.rb#L55)

This checks stocks of license keys for the `Variant` when the user tries to pick up an item.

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



Order#finalize!
-> InventoryUnit.assign_opening_inventory
  -> order.line_items.each do |line_item|
        increase(order, line_item.variant, line_item.quantity)
      end
      -> InventoryUnit#increase_with_electronic_shipments
         -> InventoryUnit#create_electronic_units

ShipmentObserver#before_transition
 def before_transition(shipment, transition)
    if transition.to == "shipped" && shipment.electronic?
      shipment.electronic_delivery!
    end
  end
-> Shipment#electronic_delivery!
  def electronic_delivery!
    inventory_units.each do |inventory_unit|
      if inventory_unit.license_keys.empty? && inventory_unit.has_electronic_delivery_keys?
        inventory_unit.populate_license_keys
        inventory_unit.reload
      end
    end
  end
-> InventoryUnit#populate_license_keys
  def populate_license_keys
    license_key_populator.populate(self, electronic_delivery_keys)
  end
-> LicenseKeyPopulator#populate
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
    def assign_keys!(keys, inventory_unit)
      timestamp = DateTime.now
      keys.each { |key| key.update_attributes!(inventory_unit_id: inventory_unit.id, activated_on: timestamp) }
    end
-> 

