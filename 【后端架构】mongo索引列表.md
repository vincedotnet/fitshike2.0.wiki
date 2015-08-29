db.auth_self.ensureIndex({'emailLower':1}, {"background":true})
db.auth_self.ensureIndex({'anonId':1}, {"background":true})
db.auth_self.ensureIndex({'pwdToken':1}, {"background":true})

db.user_info.ensureIndex({'emailLower':1}, {"background":true})
db.user_info.ensureIndex({'name':1}, {"background":true})
db.user_info.ensureIndex({'uuid':1}, {"background":true})
db.user_info.ensureIndex({'nameOrig':1}, {"background":true})
db.user_info.ensureIndex({'nameStep':1}, {"background":true})

db.target_metrics.ensureIndex({'metric':1}, {"background":true})
db.target_metrics.ensureIndex({'userId':1, 'metric':1, 'x':1}, {"background":true})
db.feed_entry.ensureIndex({'type':1}, {"background":true})
db.feed_entry.ensureIndex({'expire':1, 'type':1}, {"background":true})
db.feed_entry.ensureIndex({'timestamp':1}, {"background":true})

db.gym_order.ensureIndex({'gymId':1}, {"background":true})
db.gym_order.ensureIndex({'token':1}, {"unique":true, "background":true})
db.gym_order.ensureIndex({'consumedTime':-1}, {"background":true})
db.gym_order.ensureIndex({'reportId':1}, {"background":true})

db.gym_order_report.ensureIndex({'gymId':1}, {"background":true})

db.gym_info.ensureIndex({'weight':-1}, {"background":true})
db.gym_info.ensureIndex({'ct':-1}, {"background":true})
db.gym_info.ensureIndex({'searchCityId':1}, {"background":true})

db.payment_order.ensureIndex({'orderCode':1}, {"background":true})
db.payment_order.ensureIndex({'newlyTime':-1}, {"background":true})
db.payment_order.ensureIndex({'consumedTime':-1}, {"background":true})
db.payment_order.ensureIndex({'status':1}, {"background":true})   

db.timeline_entry.ensureIndex({'userId':1}, {"background":true})
db.timeline_entry.ensureIndex({'type':1}, {"background":true})
db.timeline_entry.ensureIndex({'sortScore':1}, {"background":true})

db.gym_card_pool.ensureIndex({'cardNo':1}, {"background":true})
db.gym_card_pool.ensureIndex({'batchId':1}, {"background":true})
db.gym_card_pool.ensureIndex({'giveOut':1}, {"background":true})

db.event_hongbao.ensureIndex({'record':1}, {"background":true})
db.event_hongbao.ensureIndex({'phone':1}, {"background":true})

db.payment_coupon.ensureIndex({'coupon':1}, {"background":true}) 

db.wallet_record.ensureIndex({'userId':1}, {"background":true}) 

============= 上面是已经done了的，下面不是 =================


   应该不用???db.calendar_date.ensureIndex({'userId':1, 'date':1}, {"background":true})

   应该不用???db.intent_record.ensureIndex({'userId':1}, {"background":true})



========= fitshike2_source =========

ocm

event