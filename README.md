import copy


def _validate_non_empty_text(text, field_label):
    if text is None or not str(text).strip():
        raise ValueError(f"{field_label} must not be blank.")
    return str(text).strip()


class DeliveryAddress:
    def __init__(self, city, street, building_number):
        self.city = _validate_non_empty_text(city, "City")
        self.street = _validate_non_empty_text(street, "Street")
        
        if int(building_number) <= 0:
            raise ValueError("Building number must be a positive integer.")
        self.building_number = int(building_number)

    def get_full_address(self):
        return f"Bldg {self.building_number}, {self.street} St., {self.city}"


class Shipment:
    def __init__(self, tracking_code, description, weight, delivery_fee, destination):
        self._tracking_code = _validate_non_empty_text(tracking_code, "Tracking code")
        self.description = description
        self.weight = weight
        self._delivery_fee = 0.0
        self.update_delivery_fee(delivery_fee)
        self.destination = destination

    @property
    def tracking_code(self):
        return self._tracking_code

    @property
    def description(self):
        return self._description

    @description.setter
    def description(self, val):
        self._description = _validate_non_empty_text(val, "Description")

    @property
    def weight(self):
        return self._weight

    @weight.setter
    def weight(self, val):
        numeric_weight = float(val)
        if numeric_weight <= 0:
            raise ValueError("Weight must be greater than zero.")
        self._weight = numeric_weight

    @property
    def delivery_fee(self):
        return self._delivery_fee

    def _set_delivery_fee(self, val):
        self._delivery_fee = val

    @property
    def destination(self):
        return self._destination

    @destination.setter
    def destination(self, val):
        if not isinstance(val, DeliveryAddress):
            raise ValueError("A valid DeliveryAddress object is required.")
        self._destination = val

    @property
    def estimated_cost(self):
        return self.delivery_fee + (self.weight * 5)

    def update_delivery_fee(self, new_fee):
        numeric_fee = float(new_fee)
        if numeric_fee <= 0:
            raise ValueError("Delivery fee must be greater than zero.")
        self._set_delivery_fee(numeric_fee)

    def print_shipment(self):
        print(f"Tracking Code       : {self.tracking_code}")
        print(f"Description         : {self.description}")
        print(f"Weight              : {self.weight:g} KG")
        print(f"Delivery Fee        : {self.delivery_fee:g} EGP")
        print(f"Destination Address : {self.destination.get_full_address()}")
        print(f"Estimated Cost      : {self.estimated_cost:g} EGP")


class StandardShipment(Shipment):
    def print_shipment(self):
        print("\n[Standard Shipment]")
        super().print_shipment()


class ExpressShipment(Shipment):
    def __init__(self, tracking_code, description, weight, delivery_fee, destination, extra_fee):
        super().__init__(tracking_code, description, weight, delivery_fee, destination)
        self.extra_fee = extra_fee

    @property
    def extra_fee(self):
        return self._extra_fee

    @extra_fee.setter
    def extra_fee(self, val):
        numeric_extra = float(val)
        if numeric_extra < 0:
            raise ValueError("Extra fee cannot be negative.")
        self._extra_fee = numeric_extra

    @property
    def estimated_cost(self):
        return super().estimated_cost + self.extra_fee

    def print_shipment(self):
        print("\n[Express Shipment]")
        print(f"Tracking Code       : {self.tracking_code}")
        print(f"Description         : {self.description}")
        print(f"Weight              : {self.weight:g} KG")
        print(f"Delivery Fee        : {self.delivery_fee:g} EGP")
        print(f"Extra Fee           : {self.extra_fee:g} EGP")
        print(f"Destination Address : {self.destination.get_full_address()}")
        print(f"Estimated Cost      : {self.estimated_cost:g} EGP")


class InternationalShipment(Shipment):
    def __init__(self, tracking_code, description, weight, delivery_fee, destination, destination_country, customs_fee):
        super().__init__(tracking_code, description, weight, delivery_fee, destination)
        self.destination_country = destination_country
        self.customs_fee = customs_fee

    @property
    def destination_country(self):
        return self._destination_country

    @destination_country.setter
    def destination_country(self, val):
        self._destination_country = _validate_non_empty_text(val, "Destination country")

    @property
    def customs_fee(self):
        return self._customs_fee

    @customs_fee.setter
    def customs_fee(self, val):
        numeric_customs = float(val)
        if numeric_customs < 0:
            raise ValueError("Customs fee cannot be negative.")
        self._customs_fee = numeric_customs

    @property
    def estimated_cost(self):
        return super().estimated_cost + self.customs_fee

    def print_shipment(self):
        print("\n[International Shipment]")
        print(f"Tracking Code       : {self.tracking_code}")
        print(f"Description         : {self.description}")
        print(f"Weight              : {self.weight:g} KG")
        print(f"Delivery Fee        : {self.delivery_fee:g} EGP")
        print(f"Destination Country : {self.destination_country}")
        print(f"Customs Fee         : {self.customs_fee:g} EGP")
        print(f"Destination Address : {self.destination.get_full_address()}")
        print(f"Estimated Cost      : {self.estimated_cost:g} EGP")


class DeliveryCenter:
    MAX_SHIPMENTS = 20

    def __init__(self, center_name):
        self.center_name = _validate_non_empty_text(center_name, "Center name")
        self._shipments = [None] * self.MAX_SHIPMENTS

    def __getitem__(self, idx):
        if 0 <= idx < self.MAX_SHIPMENTS:
            return self._shipments[idx]
        return None

    def __setitem__(self, idx, item):
        if 0 <= idx < self.MAX_SHIPMENTS:
            self._shipments[idx] = item

    def add_shipment(self, shipment):
        for slot in range(self.MAX_SHIPMENTS):
            if self._shipments[slot] is None:
                self._shipments[slot] = shipment
                return True
        return False

    def find_by_tracking_code(self, code):
        return next(
            (item for item in self._shipments if item is not None and item.tracking_code == code),
            None
        )

    def remove_shipment(self, code):
        for slot in range(self.MAX_SHIPMENTS):
            current = self._shipments[slot]
            if current is not None and current.tracking_code == code:
                self._shipments[slot] = None
                return True
        return False

    def print_all_shipments(self):
        border = "*" * 45
        print(f"\n{border}")
        print(f"Delivery Center: {self.center_name}")
        print(border)

        has_shipments = False
        for item in self._shipments:
            if item is not None:
                item.print_shipment()
                print("-" * 45)
                has_shipments = True

        if not has_shipments:
            print("No active shipments found in this center.")


def prompt_base_shipment_info(step_num):
    print(f"\n--- Enter Data for Shipment #{step_num} ---")
    code = input("Tracking Code: ").strip()
    desc = input("Description: ").strip()
    wt = float(input("Weight (KG): "))
    fee = float(input("Delivery Fee (EGP): "))
    city = input("City: ").strip()
    street = input("Street: ").strip()
    bldg = int(input("Building Number: "))
    addr = DeliveryAddress(city, street, bldg)
    return code, desc, wt, fee, addr


def create_standard_shipment():
    while True:
        try:
            base_info = prompt_base_shipment_info(1)
            return StandardShipment(*base_info)
        except ValueError as err:
            print(f"Input Error: {err}\nPlease re-enter the shipment details.")


def create_express_shipment():
    while True:
        try:
            base_info = prompt_base_shipment_info(2)
            extra = float(input("Extra Fee (EGP): "))
            return ExpressShipment(*base_info, extra)
        except ValueError as err:
            print(f"Input Error: {err}\nPlease re-enter the shipment details.")


def create_international_shipment():
    while True:
        try:
            base_info = prompt_base_shipment_info(3)
            country = input("Destination Country: ").strip()
            customs = float(input("Customs Fee (EGP): "))
            return InternationalShipment(*base_info, country, customs)
        except ValueError as err:
            print(f"Input Error: {err}\nPlease re-enter the shipment details.")


def main():
    while True:
        try:
            name = input("Enter Delivery Center Name: ").strip()
            hub = DeliveryCenter(name)
            break
        except ValueError as err:
            print(f"Input Error: {err}")

    incoming_shipments = [
        create_standard_shipment(),
        create_express_shipment(),
        create_international_shipment()
    ]

    for item in incoming_shipments:
        if hub.add_shipment(item):
            print("-> Shipment added successfully.")
        else:
            print("-> Delivery center capacity is full.")

    hub.print_all_shipments()

    search_code = input("\nEnter a tracking code to search: ").strip()
    result = hub.find_by_tracking_code(search_code)
    if result is not None:
        print("\nShipment Located:")
        result.print_shipment()
    else:
        print("No shipment matches that tracking code.")

    delete_code = input("\nEnter a tracking code to remove: ").strip()
    if hub.remove_shipment(delete_code):
        print("Shipment deleted successfully.")
    else:
        print("Tracking code not found; nothing removed.")

    print("\n--- Updated Shipments List ---")
    hub.print_all_shipments()

    print("\n--- Shallow Copy Demonstration ---")
    addr_original = DeliveryAddress("Giza", "Dokki Street", 42)
    addr_clone = copy.copy(addr_original)
    addr_clone.city = "Mansoura"
    addr_clone.street = "Gomhoria Street"
    addr_clone.building_number = 10
    print("Original:", addr_original.get_full_address())
    print("Cloned  :", addr_clone.get_full_address())


if __name__ == "__main__":
    main()
