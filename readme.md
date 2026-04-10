buildings [icon: building, color: green] {
  id serial pk
  name varchar(20)
  address text
  city varchar(30)
  state varchar(30)
  total_floors int

  created_at timestamp
}

shaft [icon: columns, color: blue] {
  id serial pk
  building_id int fk
  shaft_code varchar(5)
  min_floor int
  max_floor int

  created_at timestamp
}

elevator [color: purple] {
  id serial pk
  shaft_id int fk
  model varchar(20)
  capacity_kg int
  speed_kmph int

  commissioned_at timestamp
}

elevator_status [icon: log, color: Orange] {
  id serial pk
  elevator_id int fk
  status enum('idle', 'running', 'maintenance')
  current_floor int

  status_at timestamp
}

maintenance [icon: maintenance, color: red] {
  id serial pk
  elevator_id int fk
  maintenance_type varchar(50)
  description text
  performed_by varchar(30)
  started_at timestamp
  end_at timestamp
  is_active boolean
}

floor [icon: floor, color: Green] {
  id serial pk
  building_id int fk
  floor_number int
  lable varchar(10)
}

ride_allocation [color: orange] {
  id serial pk
  request_id int fk
  elevator_id int fk
  assinged_at timestamp
  completed_at timestamp
}

floor_request [color: white] {
  id serial pk
  floor_id int fk
  status varchar(10)
  requested_at timestamp
}

ride_log [color: yellow] {
  id serial pk
  allocation_id int fk
  origin_floor int
  destination_floor int
  passenger_count int

  logged_at timestamp
}


floor.building_id > buildings.id: [color: black]

shaft.building_id > buildings.id: [color: blue]

elevator.shaft_id - shaft.id: [color: purple]

elevator_status.elevator_id - elevator.id: [color: orange]

maintenance.elevator_id - elevator.id: [color: red]

floor_request.floor_id > floor.id: [color: black]

ride_allocation.request_id - floor_request.id

ride_allocation.elevator_id > elevator.id: [color: orange]

ride_log.allocation_id > ride_allocation.id: [color: yellow]







