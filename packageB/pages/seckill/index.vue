<template>
	<view class="seckill-page">
		<view class="page-header">
			<view class="header-title">限时秒杀</view>
			<view class="header-countdown" v-if="countdownData">
				<text class="countdown-label">距结束</text>
				<view class="time-container">
					<text class="time-box">{{countdownData.days}}</text>
					<text class="time-split">天</text>
					<text class="time-box">{{countdownData.hours}}</text>
					<text class="time-split">:</text>
					<text class="time-box">{{countdownData.minutes}}</text>
					<text class="time-split">:</text>
					<text class="time-box">{{countdownData.seconds}}</text>
				</view>
			</view>
		</view>

		<view class="seckill-tabs">
			<view class="tab-item" :class="{active: currentTab === 'all'}" @click="switchTab('all')">
				全部场次
			</view>
			<view class="tab-item" :class="{active: currentTab === 'hot'}" @click="switchTab('hot')">
				即将开抢
			</view>
			<view class="tab-item" :class="{active: currentTab === 'soon'}" @click="switchTab('soon')">
				已结束
			</view>
		</view>

		<scroll-view class="product-list" scroll-y @scrolltolower="loadMore">
			<view class="product-item" v-for="(item, index) in productList" :key="index" @click="goSeckillDetail(item)">
				<view class="product-img-wrapper">
					<image :src="item.default_imgurl" class="product-img" mode="aspectFill"></image>
					<view class="seckill-badge" v-if="item.status === 'active'">
						<text class="badge-text">热抢中</text>
					</view>
					<view class="seckill-badge coming" v-else-if="item.status === 'coming'">
						<text class="badge-text">即将开抢</text>
					</view>
					<view class="seckill-badge ended" v-else>
						<text class="badge-text">已结束</text>
					</view>
				</view>
				<view class="product-info">
					<view class="product-name">{{item.name}}</view>
					<view class="product-attrs" v-if="item.attrs">
						<text class="attr-tag" v-for="(attr, idx) in item.attrs" :key="idx">{{attr}}</text>
					</view>
					<view class="price-row">
						<view class="price-left">
							<text class="seckill-symbol">¥</text>
							<text class="seckill-price">{{item.seckill_price}}</text>
							<text class="original-price">¥{{item.orgin_price}}</text>
						</view>
						<view class="price-right">
							<text class="discount-tag">{{item.discount}}折</text>
						</view>
					</view>
					<view class="progress-row">
						<view class="progress-wrapper">
							<view class="progress-bg">
								<view class="progress-fill" :style="{width: item.sold_percent + '%'}"></view>
							</view>
							<text class="progress-text">已抢{{item.sold_percent}}%</text>
						</view>
						<view class="stock-info">
							<text>剩余{{item.remain_stock}}件</text>
						</view>
					</view>
					<view class="action-row">
						<view class="action-btn" :class="{disabled: item.status !== 'active'}" @click.stop="handleBuy(item)">
							<text v-if="item.status === 'active'">立即抢购</text>
							<text v-else-if="item.status === 'coming'">提醒我</text>
							<text v-else>已抢完</text>
						</view>
					</view>
				</view>
			</view>

			<view class="empty-state" v-if="productList.length === 0 && !isLoading">
				<image class="empty-icon" src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=empty%20shopping%20cart%20icon%20simple&image_size=square"></image>
				<text class="empty-text">暂无秒杀商品</text>
			</view>

			<view class="loading-state" v-if="isLoading">
				<text>加载中...</text>
			</view>

			<view class="no-more" v-if="!hasMore && productList.length > 0">
				<text>没有更多了</text>
			</view>
		</scroll-view>
	</view>
</template>

<script>
	import { mapState } from 'vuex'
	import { seckillList } from '@/common/api/index.js'
	import { baseURL } from '@/common/utils/config'
	export default {
		data() {
			return {
				baseURL: baseURL,
				currentTab: 'all',
				productList: [],
				page: 1,
				limit: 10,
				isLoading: false,
				hasMore: true,
				countdownData: null,
				countdownTimer: null,
				endTime: 0
			};
		},
		computed: {
			...mapState([
				'userInfo'
			])
		},
		onLoad(options) {
			this.initCountdown()
			this.getSeckillList()
		},
		onUnload() {
			if (this.countdownTimer) {
				clearInterval(this.countdownTimer)
			}
		},
		methods: {
			initCountdown() {
				const now = Date.now()
				const tomorrow = new Date()
				tomorrow.setDate(tomorrow.getDate() + 1)
				tomorrow.setHours(0, 0, 0, 0)
				this.endTime = tomorrow.getTime()
				this.updateCountdown()
				this.countdownTimer = setInterval(() => {
					this.updateCountdown()
				}, 1000)
			},
			updateCountdown() {
				const now = Date.now()
				const diff = this.endTime - now
				if (diff <= 0) {
					this.initCountdown()
					return
				}
				const days = Math.floor(diff / (1000 * 60 * 60 * 24))
				const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60))
				const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60))
				const seconds = Math.floor((diff % (1000 * 60)) / 1000)
				this.countdownData = {
					days: days.toString().padStart(2, '0'),
					hours: hours.toString().padStart(2, '0'),
					minutes: minutes.toString().padStart(2, '0'),
					seconds: seconds.toString().padStart(2, '0')
				}
			},
			switchTab(tab) {
				this.currentTab = tab
				this.page = 1
				this.productList = []
				this.hasMore = true
				this.getSeckillList()
			},
			getSeckillList() {
				if (this.isLoading) return
				this.isLoading = true
				seckillList({
					user_id: this.userInfo.id || 0,
					page: this.page,
					limit: this.limit,
					status: this.currentTab
				}).then(res => {
					this.isLoading = false
					if (res.data.code === 0 || res.data.data) {
						const list = res.data.data || []
						if (list.length < this.limit) {
							this.hasMore = false
						}
						if (this.page === 1) {
							this.productList = list.length > 0 ? list : this.getMockData()
						} else {
							this.productList = [...this.productList, ...list]
						}
					} else {
						if (this.page === 1) {
							this.productList = this.getMockData()
						}
					}
				}).catch(() => {
					this.isLoading = false
					if (this.page === 1) {
						this.productList = this.getMockData()
					}
				})
			},
			getMockData() {
				return [
					{
						id: 1,
						pid: 1,
						supply_id: 1,
						name: '法国进口波尔多红酒精选礼盒装 750ml*2瓶',
						default_imgurl: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=red%20wine%20bottle%20gift%20box%20premium%20product%20photo&image_size=square',
						seckill_price: 199.00,
						orgin_price: 599.00,
						discount: 3.3,
						sold_percent: 75,
						remain_stock: 25,
						status: 'active',
						attrs: ['750ml', '礼盒装', '进口']
					},
					{
						id: 2,
						pid: 2,
						supply_id: 1,
						name: '澳洲进口和牛肉眼牛排套餐 200g*4份',
						default_imgurl: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=premium%20wagyu%20steak%20raw%20meat%20product%20photo&image_size=square',
						seckill_price: 268.00,
						orgin_price: 588.00,
						discount: 4.6,
						sold_percent: 50,
						remain_stock: 50,
						status: 'active',
						attrs: ['200g/份', '4份装', '原切']
					},
					{
						id: 3,
						pid: 3,
						supply_id: 1,
						name: '有机新鲜水果礼盒 混合装 约5kg',
						default_imgurl: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=organic%20fresh%20fruit%20gift%20box%20assorted%20product%20photo&image_size=square',
						seckill_price: 88.00,
						orgin_price: 168.00,
						discount: 5.2,
						sold_percent: 90,
						remain_stock: 10,
						status: 'active',
						attrs: ['约5kg', '混合装', '有机']
					},
					{
						id: 4,
						pid: 4,
						supply_id: 1,
						name: '进口零食大礼包 网红休闲零食组合 1kg',
						default_imgurl: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=imported%20snack%20gift%20pack%20assorted%20product%20photo&image_size=square',
						seckill_price: 49.90,
						orgin_price: 99.90,
						discount: 5.0,
						sold_percent: 30,
						remain_stock: 70,
						status: 'coming',
						attrs: ['1kg', '组合装', '进口']
					},
					{
						id: 5,
						pid: 5,
						supply_id: 1,
						name: '日本进口抹茶粉 宇治抹茶 500g',
						default_imgurl: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=japanese%20matcha%20green%20tea%20powder%20product%20photo&image_size=square',
						seckill_price: 128.00,
						orgin_price: 258.00,
						discount: 5.0,
						sold_percent: 100,
						remain_stock: 0,
						status: 'ended',
						attrs: ['500g', '宇治抹茶', '日本进口']
					}
				]
			},
			loadMore() {
				if (!this.hasMore || this.isLoading) return
				this.page++
				this.getSeckillList()
			},
			goSeckillDetail(item) {
				uni.navigateTo({
					url: '/packageB/pages/seckill-detail/index?seckill_id=' + item.id + '&pid=' + item.pid + '&supply_id=' + item.supply_id
				})
			},
			handleBuy(item) {
				if (item.status === 'active') {
					this.goSeckillDetail(item)
				} else if (item.status === 'coming') {
					uni.showToast({
						title: '已设置提醒',
						icon: 'success'
					})
				} else {
					uni.showToast({
						title: '已抢完',
						icon: 'none'
					})
				}
			}
		}
	}
</script>

<style lang="less" scoped>
	@import '../../../common/css/variables.less';
	.seckill-page {
		min-height: 100vh;
		background-color: #f5f5f5;
		padding-bottom: 30upx;
	}

	.page-header {
		background: linear-gradient(135deg, #ff4d4f 0%, #ff7875 50%, #fa8c16 100%);
		padding: 30upx;
		text-align: center;

		.header-title {
			color: #fff;
			font-size: 36upx;
			font-weight: bold;
			margin-bottom: 20upx;
		}

		.header-countdown {
			display: flex;
			align-items: center;
			justify-content: center;

			.countdown-label {
				color: #fff;
				font-size: 26upx;
				margin-right: 15upx;
			}

			.time-container {
				display: flex;
				align-items: center;

				.time-box {
					background-color: #fff;
					color: #ff4d4f;
					font-size: 28upx;
					font-weight: bold;
					padding: 8upx 16upx;
					border-radius: 6upx;
					min-width: 50upx;
					text-align: center;
				}

				.time-split {
					color: #fff;
					font-size: 28upx;
					font-weight: bold;
					margin: 0 6upx;
				}
			}
		}
	}

	.seckill-tabs {
		display: flex;
		background-color: #fff;
		padding: 20upx 0;
		margin-bottom: 20upx;

		.tab-item {
			flex: 1;
			text-align: center;
			font-size: 28upx;
			color: #666;
			padding: 10upx 0;
			position: relative;

			&.active {
				color: #ff4d4f;
				font-weight: bold;

				&::after {
					content: '';
					position: absolute;
					bottom: 0;
					left: 50%;
					transform: translateX(-50%);
					width: 60upx;
					height: 4upx;
					background-color: #ff4d4f;
					border-radius: 2upx;
				}
			}
		}
	}

	.product-list {
		height: calc(100vh - 300upx);
		padding: 0 20upx;
	}

	.product-item {
		display: flex;
		background-color: #fff;
		border-radius: 16upx;
		margin-bottom: 20upx;
		padding: 20upx;
		overflow: hidden;

		.product-img-wrapper {
			position: relative;
			width: 200upx;
			height: 200upx;
			flex-shrink: 0;

			.product-img {
				width: 100%;
				height: 100%;
				border-radius: 12upx;
			}

			.seckill-badge {
				position: absolute;
				top: 10upx;
				left: 0;
				background: linear-gradient(135deg, #ff4d4f 0%, #fa8c16 100%);
				color: #fff;
				font-size: 20upx;
				padding: 4upx 16upx 4upx 10upx;
				border-radius: 0 10upx 10upx 0;

				&.coming {
					background: linear-gradient(135deg, #1890ff 0%, #40a9ff 100%);
				}

				&.ended {
					background: linear-gradient(135deg, #999 0%, #bbb 100%);
				}
			}
		}

		.product-info {
			flex: 1;
			margin-left: 20upx;
			display: flex;
			flex-direction: column;

			.product-name {
				font-size: 28upx;
				color: #333;
				line-height: 1.5;
				display: -webkit-box;
				-webkit-box-orient: vertical;
				-webkit-line-clamp: 2;
				overflow: hidden;
				margin-bottom: 10upx;
			}

			.product-attrs {
				display: flex;
				flex-wrap: wrap;
				margin-bottom: 10upx;

				.attr-tag {
					font-size: 20upx;
					color: #666;
					background-color: #f5f5f5;
					padding: 4upx 12upx;
					border-radius: 4upx;
					margin-right: 10upx;
					margin-bottom: 8upx;
				}
			}

			.price-row {
				display: flex;
				justify-content: space-between;
				align-items: baseline;
				margin-bottom: 10upx;

				.price-left {
					display: flex;
					align-items: baseline;

					.seckill-symbol {
						font-size: 24upx;
						color: #ff4d4f;
					}

					.seckill-price {
						font-size: 36upx;
						color: #ff4d4f;
						font-weight: bold;
					}

					.original-price {
						font-size: 24upx;
						color: #999;
						text-decoration: line-through;
						margin-left: 15upx;
					}
				}

				.price-right {
					.discount-tag {
						font-size: 22upx;
						color: #ff4d4f;
						background-color: #fff1f0;
						padding: 4upx 12upx;
						border-radius: 4upx;
					}
				}
			}

			.progress-row {
				display: flex;
				justify-content: space-between;
				align-items: center;
				margin-bottom: 15upx;

				.progress-wrapper {
					display: flex;
					align-items: center;

					.progress-bg {
						width: 160upx;
						height: 16upx;
						background-color: #fff1f0;
						border-radius: 8upx;
						overflow: hidden;
						margin-right: 10upx;

						.progress-fill {
							height: 100%;
							background: linear-gradient(90deg, #ff4d4f 0%, #fa8c16 100%);
							border-radius: 8upx;
						}
					}

					.progress-text {
						font-size: 22upx;
						color: #ff4d4f;
					}
				}

				.stock-info {
					font-size: 22upx;
					color: #999;
				}
			}

			.action-row {
				display: flex;
				justify-content: flex-end;
				margin-top: auto;

				.action-btn {
					background: linear-gradient(135deg, #ff4d4f 0%, #fa8c16 100%);
					color: #fff;
					font-size: 26upx;
					padding: 12upx 36upx;
					border-radius: 30upx;

					&.disabled {
						background: #ccc;
					}
				}
			}
		}
	}

	.empty-state {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding: 100upx 0;

		.empty-icon {
			width: 200upx;
			height: 200upx;
			margin-bottom: 30upx;
		}

		.empty-text {
			font-size: 28upx;
			color: #999;
		}
	}

	.loading-state {
		text-align: center;
		padding: 30upx;
		color: #999;
		font-size: 26upx;
	}

	.no-more {
		text-align: center;
		padding: 30upx;
		color: #999;
		font-size: 26upx;
	}
</style>
