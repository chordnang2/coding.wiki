^ array:21 [▼
  0 => array:3 [▼
    "query" => "select sum(`ton`) as aggregate from `kdc_daily0301s` where `tgl_rfid` = ?"
    "bindings" => array:1 [▶]
    "time" => 2.33
  ]
  1 => array:3 [▼
    "query" => "select sum(`ton`) as aggregate from `kdc_daily0301s` where month(`tgl_rfid`) = ?"
    "bindings" => array:1 [▶]
    "time" => 2.29
  ]
  2 => array:3 [▼
    "query" => "select sum(`ton`) as aggregate from `kdc_daily0301s` where year(`tgl_rfid`) = ?"
    "bindings" => array:1 [▶]
    "time" => 2.35
  ]
  3 => array:3 [▼
    "query" => "select count(*)as count from `kdc_daily0301s` where `tgl_rfid` = ? group by `tractor`"
    "bindings" => array:1 [▶]
    "time" => 2.35
  ]
  4 => array:3 [▼
    "query" => "select sum(ton)as sum from `kdc_daily0301s` where `tgl_rfid` = ? group by `tractor`"
    "bindings" => array:1 [▶]
    "time" => 2.44
  ]
  5 => array:3 [▼
    "query" => "select sum(ton) as sum_ton, HOUR(date_time) as hour from `kdc_daily0301s` where `tgl_rfid` = ? group by `hour` order by `ticket_number` asc"
    "bindings" => array:1 [▶]
    "time" => 2.6
  ]
  6 => array:3 [▼
    "query" => "select sum(ton) as sum_ton,tractor from `kdc_daily0301s` where `tgl_rfid` = ? group by `tractor` order by `tractor` asc"
    "bindings" => array:1 [▶]
    "time" => 2.36
  ]
  7 => array:3 [▼
    "query" => "select sum(`capacity`) as aggregate from `kdc_s_ims0305s` where `tanggal` = ?"
    "bindings" => array:1 [▶]
    "time" => 7.07
  ]
  8 => array:3 [▼
    "query" => "select sum(`capacity`) as aggregate from `kdc_s_ims0305s` where month(`tanggal`) = ?"
    "bindings" => array:1 [▶]
    "time" => 6.11
  ]
  9 => array:3 [▼
    "query" => "select sum(`capacity`) as aggregate from `kdc_s_ims0305s` where year(`tanggal`) = ?"
    "bindings" => array:1 [▶]
    "time" => 6.4
  ]
  10 => array:3 [▼
    "query" => "select count(*)as count from `kdc_s_ims0305s` where `tanggal` = ? group by `dump_truck`"
    "bindings" => array:1 [▶]
    "time" => 6.69
  ]
  11 => array:3 [▼
    "query" => "select sum(capacity)as sum from `kdc_s_ims0305s` where `tanggal` = ? group by `dump_truck`"
    "bindings" => array:1 [▶]
    "time" => 6.8
  ]
  12 => array:3 [▼
    "query" => "select sum(capacity) as sum_ton, HOUR(date_time) as hour from `kdc_s_ims0305s` where `tanggal` = ? group by `hour` order by `ticket_no` asc"
    "bindings" => array:1 [▶]
    "time" => 6.67
  ]
  13 => array:3 [▼
    "query" => "select sum(capacity)as sum_ton,dump_truck from `kdc_s_ims0305s` where `tanggal` = ? group by `dump_truck` order by `dump_truck` asc"
    "bindings" => array:1 [▶]
    "time" => 6.44
  ]
  14 => array:3 [▼
    "query" => "select sum(`tonase`) as aggregate from `kdc_dt0309s` where `date` = ?"
    "bindings" => array:1 [▶]
    "time" => 0.37
  ]
  15 => array:3 [▼
    "query" => "select sum(`tonase`) as aggregate from `kdc_dt0309s` where month(`date`) = ?"
    "bindings" => array:1 [▶]
    "time" => 0.3
  ]
  16 => array:3 [▼
    "query" => "select sum(`tonase`) as aggregate from `kdc_dt0309s` where year(`date`) = ?"
    "bindings" => array:1 [▶]
    "time" => 0.31
  ]
  17 => array:3 [▼
    "query" => "select sum(rit_by_actual)as count from `kdc_dt0309s` where `date` = ? group by `unit`"
    "bindings" => array:1 [▶]
    "time" => 0.34
  ]
  18 => array:3 [▼
    "query" => "select sum(tonase/rit_by_actual)as sum from `kdc_dt0309s` where `date` = ? group by `unit`"
    "bindings" => array:1 [▶]
    "time" => 0.31
  ]
  19 => array:3 [▼
    "query" => "select sum(tonase) as sum_ton, HOUR(buang_awal_shift) as hour from `kdc_dt0309s` where `date` = ? group by `hour` order by `buang_awal_shift` asc"
    "bindings" => array:1 [▶]
    "time" => 0.34
  ]
  20 => array:3 [▼
    "query" => "select sum(tonase)as sum_ton,unit from `kdc_dt0309s` where `date` = ? group by `unit` order by `unit` asc"
    "bindings" => array:1 [▶]
    "time" => 0.34
  ]
]