<template>
	<view class="seckill-detail-page">
		<view class="loading-content" v-if="isLoading">
			<view class="loader"></view>
			<text class="loading-tips">加载中...</text>
		</view>
		<block v-else>
			<swiper class="product-swiper" indicator-dots="true" indicator-color="#eee" indicator-active-color="#ff4d4f">
				<swiper-item v-for="(img, index) in productImages" :key="index">
					<image :src="img" class="product-img" mode="aspectFill"></image>
				</swiper-item>
			</swiper>

			<view class="seckill-status-bar" :class="{active: seckillStatus === 'active', coming: seckillStatus === 'coming'}">
				<view class="status-text">
					<text v-if="seckillStatus === 'active'">热抢中</text>
					<text v-else-if="seckillStatus === 'coming'">即将开抢</text>
					<text v-else>已结束</text>
				</view>
				<view class="countdown-container" v-if="seckillStatus !== 'ended'">
					<text class="countdown-label">{{countdownLabel}}</text>
					<view class="countdown-time">
						<text class="time-box">{{countdownData.days}}</text>
						<text class="time-unit">天</text>
						<text class="time-box">{{countdownData.hours}}</text>
						<text class="time-split">:</text>
						<text class="time-box">{{countdownData.minutes}}</text>
						<text class="time-split">:</text>
						<text class="time-box">{{countdownData.seconds}}</text>
					</view>
				</view>
			</view>

			<view class="product-info-section">
				<view class="price-row">
					<view class="price-left">
						<text class="seckill-symbol">¥</text>
						<text class="seckill-price">{{seckillPrice}}</text>
						<text class="original-price">¥{{originalPrice}}</text>
					</view>
					<view class="price-right">
						<text class="discount-badge">{{discount}}折</text>
					</view>
				</view>
				<view class="product-name">{{productName}}</view>
				<view class="product-remarks" v-if="productRemarks">{{productRemarks}}</view>
			</view>

			<view class="stock-section">
				<view class="stock-item">
					<text class="stock-label">已售</text>
					<text class="stock-value">{{soldCount}}件</text>
				</view>
				<view class="stock-divider"></view>
				<view class="stock-item">
					<text class="stock-label">剩余</text>
					<text class="stock-value highlight">{{remainStock}}件</text>
				</view>
				<view class="stock-divider"></view>
				<view class="stock-item">
					<text class="stock-label">限购</text>
					<text class="stock-value">{{limitCount}}件/人</text>
				</view>
			</view>

			<view class="progress-section">
				<view class="progress-bar">
					<view class="progress-bg">
						<view class="progress-fill" :style="{width: soldPercent + '%'}"></view>
					</view>
					<text class="progress-text">已抢{{soldPercent}}%</text>
				</view>
			</view>

			<view class="attr-section" v-if="attrsList.length > 0">
				<view class="section-title">选择规格</view>
				<view class="attr-list">
					<view class="attr-group" v-for="(group, gIndex) in attrsList" :key="gIndex">
						<text class="attr-group-name">{{group.name}}</text>
						<view class="attr-items">
							<view class="attr-item" 
								:class="{selected: selectedAttrs[gIndex] === item}" 
								v-for="(item, aIndex) in group.items" 
								:key="aIndex"
								@click="selectAttr(gIndex, item)">
								{{item}}
							</view>
						</view>
					</view>
				</view>
			</view>

			<view class="quantity-section">
				<view class="section-title">购买数量</view>
				<view class="quantity-control">
					<view class="quantity-btn" :class="{disabled: buyCount <= 1}" @click="decreaseCount">-</view>
					<input type="number" class="quantity-input" :value="buyCount" disabled />
					<view class="quantity-btn" :class="{disabled: buyCount >= maxBuyCount}" @click="increaseCount">+</view>
				</view>
				<text class="quantity-tip" v-if="remainStock < maxBuyCount">库存不足，仅剩{{remainStock}}件</text>
			</view>

			<view class="detail-section">
				<view class="section-title">商品详情</view>
				<view class="detail-tabs">
					<view class="tab-item" :class="{active: currentTab === 'detail'}" @click="switchTab('detail')">商品详情</view>
					<view class="tab-item" :class="{active: currentTab === 'specs'}" @click="switchTab('specs')">商品规格</view>
					<view class="tab-item" :class="{active: currentTab === 'service'}" @click="switchTab('service')">售后保障</view>
				</view>
				<rich-text :nodes="detailContent" class="detail-content"></rich-text>
			</view>
		</block>

		<view class="bottom-action-bar">
			<view class="action-item" @click="goHome">
				<image class="action-icon" src="/static/logo.png"></image>
				<text class="action-text">首页</text>
			</view>
			<view class="action-item" @click="goCart">
				<image class="action-icon" src="/static/logo.png"></image>
				<text class="action-text">购物车</text>
			</view>
			<view class="main-actions">
				<view class="action-btn add-cart" :class="{disabled: seckillStatus !== 'active'}" @click="addCart">
					<text>加入购物车</text>
				</view>
				<view class="action-btn buy-now" :class="{disabled: seckillStatus !== 'active', coming: seckillStatus === 'coming'}" @click="buyNow">
					<text v-if="seckillStatus === 'active'">立即抢购</text>
					<text v-else-if="seckillStatus === 'coming'">即将开抢</text>
					<text v-else>已结束</text>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	import { mapState } from 'vuex'
	import { seckillDetail, getProductInfo } from '@/common/api/index.js'
	import { baseURL } from '@/common/utils/config'
	export default {
		data() {
			return {
				baseURL: baseURL,
				seckillId: '',
				productId: '',
				supplyId: '',
				isLoading: true,
				seckillStatus: 'active',
				countdownLabel: '距结束',
				countdownData: {
					days: '00',
					hours: '00',
					minutes: '00',
					seconds: '00'
				},
				countdownTimer: null,
				endTime: 0,
				productImages: [],
				productName: '',
				productRemarks: '',
				seckillPrice: '0.00',
				originalPrice: '0.00',
				discount: '0',
				soldCount: 0,
				remainStock: 100,
				limitCount: 5,
				maxBuyCount: 5,
				soldPercent: 50,
				attrsList: [],
				selectedAttrs: [],
				buyCount: 1,
				currentTab: 'detail',
				detailContent: ''
			};
		},
		computed: {
			...mapState([
				'userInfo',
				'dianpuleibie'
			])
		},
		onLoad(options) {
			this.seckillId = options.seckill_id || ''
			this.productId = options.pid || ''
			this.supplyId = options.supply_id || ''
			this.initMockData()
			this.initCountdown()
		},
		onUnload() {
			if (this.countdownTimer) {
				clearInterval(this.countdownTimer)
			}
		},
		methods: {
			initMockData() {
				this.productImages = [
					'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=red%20wine%20bottle%20premium%20product%20photo%20studio&image_size=square',
					'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=wine%20glass%20pouring%20red%20wine%20elegant%20photo&image_size=square',
					'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=wine%20gift%20box%20packaging%20premium%20product&image_size=square'
				]
				this.productName = '法国进口波尔多红酒精选礼盒装 750ml*2瓶 送礼佳选'
				this.productRemarks = '精选优质葡萄，传统酿造工艺，口感醇厚'
				this.seckillPrice = '199.00'
				this.originalPrice = '599.00'
				this.discount = '3.3'
				this.soldCount = 75
				this.remainStock = 25
				this.limitCount = 5
				this.maxBuyCount = Math.min(this.limitCount, this.remainStock)
				this.soldPercent = 75
				this.attrsList = [
					{
						name: '规格',
						items: ['750ml*2瓶', '750ml*1瓶', '375ml*2瓶']
					},
					{
						name: '包装',
						items: ['礼盒装', '普通装']
					}
				]
				this.selectedAttrs = ['750ml*2瓶', '礼盒装']
				this.detailContent = `<div style="padding: 20px;">
					<p style="font-size: 16px; color: #333; margin-bottom: 15px;">【商品详情】</p>
					<p style="font-size: 14px; color: #666; line-height: 1.8; margin-bottom: 10px;">产品名称：法国波尔多进口红酒</p>
					<p style="font-size: 14px; color: #666; line-height: 1.8; margin-bottom: 10px;">净含量：750ml*2瓶</p>
					<p style="font-size: 14px; color: #666; line-height: 1.8; margin-bottom: 10px;">保质期：10年</p>
					<p style="font-size: 14px; color: #666; line-height: 1.8; margin-bottom: 10px;">储存方式：阴凉干燥处</p>
					<p style="font-size: 16px; color: #333; margin: 20px 0 15px;">【商品特点】</p>
					<p style="font-size: 14px; color: #666; line-height: 1.8; margin-bottom: 10px;">1. 法国波尔多产区原装进口</p>
					<p style="font-size: 14px; color: #666; line-height: 1.8; margin-bottom: 10px;">2. 精选优质葡萄，传统酿造工艺</p>
					<p style="font-size: 14px; color: #666; line-height: 1.8; margin-bottom: 10px;">3. 口感醇厚，果香浓郁</p>
					<p style="font-size: 14px; color: #666; line-height: 1.8; margin-bottom: 10px;">4. 精美礼盒包装，送礼佳选</p>
				</div>`
				this.isLoading = false
			},
			initCountdown() {
				const now = Date.now()
				const end = now + 2 * 60 * 60 * 1000
				this.endTime = end
				this.updateCountdown()
				this.countdownTimer = setInterval(() => {
					this.updateCountdown()
				}, 1000)
			},
			updateCountdown() {
				const now = Date.now()
				const diff = this.endTime - now
				if (diff <= 0) {
					this.seckillStatus = 'ended'
					clearInterval(this.countdownTimer)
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
			selectAttr(groupIndex, item) {
				this.$set(this.selectedAttrs, groupIndex, item)
			},
			decreaseCount() {
				if (this.buyCount > 1) {
					this.buyCount--
				}
			},
			increaseCount() {
				if (this.buyCount < this.maxBuyCount) {
					this.buyCount++
				}
			},
			switchTab(tab) {
				this.currentTab = tab
			},
			goHome() {
				uni.switchTab({
					url: '/pages/index/index'
				})
			},
			goCart() {
				uni.navigateTo({
					url: '/pages/index/index?current_page=cart'
				})
			},
			addCart() {
				if (this.seckillStatus !== 'active') {
					uni.showToast({
						title: this.seckillStatus === 'coming' ? '活动还未开始' : '活动已结束',
						icon: 'none'
					})
					return
				}
				if (this.attrsList.length > 0) {
					for (let i = 0; i < this.attrsList.length; i++) {
						if (!this.selectedAttrs[i]) {
							uni.showToast({
								title: '请选择' + this.attrsList[i].name,
								icon: 'none'
							})
							return
						}
					}
				}
				uni.showToast({
					title: '加入购物车成功',
					icon: 'success'
				})
			},
			buyNow() {
				if (this.seckillStatus !== 'active') {
					uni.showToast({
						title: this.seckillStatus === 'coming' ? '活动还未开始' : '活动已结束',
						icon: 'none'
					})
					return
				}
				if (this.attrsList.length > 0) {
					for (let i = 0; i < this.attrsList.length; i++) {
						if (!this.selectedAttrs[i]) {
							uni.showToast({
								title: '请选择' + this.attrsList[i].name,
								icon: 'none'
							})
							return
						}
					}
				}
				this.$gotoLogin().then(res => {
					if (res) {
						const cartItem = {
							pid: this.productId,
							supply_id: this.supplyId,
							pname: this.productName,
							property_id: '',
							rcount: this.buyCount,
							totalprice: parseFloat(this.seckillPrice) * this.buyCount,
							need_score: 0,
							default_imgurl: this.productImages[0],
							remarks: this.productRemarks,
							now_price: this.seckillPrice,
							is_virtual_shop: 0,
							extend_money: 0,
							prope: this.selectedAttrs.join('-')
						}
						uni.navigateTo({
							url: '/pages/create-order/create-order?cart=' + JSON.stringify([cartItem]) +
								'&couponKeyid=0&couponMoney=0&couponNeedMoney=0'
						})
					}
				})
			}
		}
	}
</script>

<style lang="less" scoped>
	@import '../../../common/css/variables.less';
	.seckill-detail-page {
		min-height: 100vh;
		background-color: #f5f5f5;
		padding-bottom: 120upx;
	}

	.loading-content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		height: 300upx;

		.loader {
			width: 60upx;
			height: 60upx;
			border: 8upx solid;
			border-top-color: #ff4d4f;
			border-bottom-color: rgba(0, 0, 0, 0.1);
			border-left-color: #ff4d4f;
			border-right-color: rgba(0, 0, 0, 0.1);
			border-radius: 50%;
			animation: loader 1s ease-in-out infinite;
		}

		.loading-tips {
			margin-top: 20upx;
			color: #999;
			font-size: 26upx;
		}
	}

	@keyframes loader {
		0% {
			transform: rotate(0deg);
		}

		100% {
			transform: rotate(360deg);
		}
	}

	.product-swiper {
		height: 750upx;
		background-color: #fff;

		.product-img {
			width: 100%;
			height: 100%;
		}
	}

	.seckill-status-bar {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 20upx 30upx;
		background: linear-gradient(90deg, #999 0%, #bbb 100%);

		&.active {
			background: linear-gradient(90deg, #ff4d4f 0%, #fa8c16 100%);
		}

		&.coming {
			background: linear-gradient(90deg, #1890ff 0%, #40a9ff 100%);
		}

		.status-text {
			color: #fff;
			font-size: 30upx;
			font-weight: bold;
		}

		.countdown-container {
			display: flex;
			align-items: center;

			.countdown-label {
				color: #fff;
				font-size: 26upx;
				margin-right: 15upx;
			}

			.countdown-time {
				display: flex;
				align-items: center;

				.time-box {
					background-color: #fff;
					color: #ff4d4f;
					font-size: 28upx;
					font-weight: bold;
					padding: 6upx 12upx;
					border-radius: 4upx;
					min-width: 45upx;
					text-align: center;
				}

				.time-unit {
					color: #fff;
					font-size: 24upx;
					margin: 0 6upx;
				}

				.time-split {
					color: #fff;
					font-size: 28upx;
					font-weight: bold;
					margin: 0 4upx;
				}
			}
		}
	}

	.product-info-section {
		background-color: #fff;
		padding: 25upx 30upx;
		margin-bottom: 20upx;

		.price-row {
			display: flex;
			justify-content: space-between;
			align-items: baseline;
			margin-bottom: 15upx;

			.price-left {
				display: flex;
				align-items: baseline;

				.seckill-symbol {
					font-size: 28upx;
					color: #ff4d4f;
				}

				.seckill-price {
					font-size: 44upx;
					color: #ff4d4f;
					font-weight: bold;
				}

				.original-price {
					font-size: 26upx;
					color: #999;
					text-decoration: line-through;
					margin-left: 20upx;
				}
			}

			.price-right {
				.discount-badge {
					font-size: 24upx;
					color: #ff4d4f;
					background-color: #fff1f0;
					padding: 6upx 16upx;
					border-radius: 4upx;
				}
			}
		}

		.product-name {
			font-size: 32upx;
			color: #333;
			line-height: 1.5;
			margin-bottom: 10upx;
		}

		.product-remarks {
			font-size: 24upx;
			color: #999;
		}
	}

	.stock-section {
		display: flex;
		background-color: #fff;
		padding: 25upx 30upx;
		margin-bottom: 20upx;

		.stock-item {
			flex: 1;
			display: flex;
			flex-direction: column;
			align-items: center;

			.stock-label {
				font-size: 24upx;
				color: #999;
				margin-bottom: 8upx;
			}

			.stock-value {
				font-size: 30upx;
				color: #333;
				font-weight: bold;

				&.highlight {
					color: #ff4d4f;
				}
			}
		}

		.stock-divider {
			width: 1upx;
			background-color: #eee;
		}
	}

	.progress-section {
		background-color: #fff;
		padding: 0 30upx 25upx;
		margin-bottom: 20upx;

		.progress-bar {
			display: flex;
			align-items: center;

			.progress-bg {
				flex: 1;
				height: 20upx;
				background-color: #fff1f0;
				border-radius: 10upx;
				overflow: hidden;
				margin-right: 15upx;

				.progress-fill {
					height: 100%;
					background: linear-gradient(90deg, #ff4d4f 0%, #fa8c16 100%);
					border-radius: 10upx;
				}
			}

			.progress-text {
				font-size: 24upx;
				color: #ff4d4f;
				white-space: nowrap;
			}
		}
	}

	.attr-section {
		background-color: #fff;
		padding: 25upx 30upx;
		margin-bottom: 20upx;

		.section-title {
			font-size: 28upx;
			color: #333;
			font-weight: bold;
			margin-bottom: 20upx;
		}

		.attr-list {
			.attr-group {
				margin-bottom: 20upx;

				&:last-child {
					margin-bottom: 0;
				}

				.attr-group-name {
					font-size: 26upx;
					color: #666;
					margin-bottom: 15upx;
				}

				.attr-items {
					display: flex;
					flex-wrap: wrap;

					.attr-item {
						font-size: 26upx;
						color: #666;
						background-color: #f5f5f5;
						padding: 12upx 25upx;
						border-radius: 6upx;
						margin-right: 15upx;
						margin-bottom: 15upx;

						&.selected {
							color: #ff4d4f;
							background-color: #fff1f0;
							border: 2upx solid #ff4d4f;
						}
					}
				}
			}
		}
	}

	.quantity-section {
		background-color: #fff;
		padding: 25upx 30upx;
		margin-bottom: 20upx;

		.section-title {
			font-size: 28upx;
			color: #333;
			font-weight: bold;
			margin-bottom: 20upx;
		}

		.quantity-control {
			display: flex;
			align-items: center;

			.quantity-btn {
				width: 60upx;
				height: 60upx;
				display: flex;
				align-items: center;
				justify-content: center;
				background-color: #f5f5f5;
				color: #666;
				font-size: 36upx;
				border-radius: 6upx;

				&.disabled {
					background-color: #eee;
					color: #ccc;
				}
			}

			.quantity-input {
				width: 120upx;
				height: 60upx;
				text-align: center;
				font-size: 28upx;
				color: #333;
				background-color: #fff;
				margin: 0 15upx;
			}
		}

		.quantity-tip {
			font-size: 22upx;
			color: #ff4d4f;
			margin-top: 10upx;
		}
	}

	.detail-section {
		background-color: #fff;
		margin-bottom: 20upx;

		.section-title {
			font-size: 28upx;
			color: #333;
			font-weight: bold;
			padding: 25upx 30upx 0;
		}

		.detail-tabs {
			display: flex;
			padding: 20upx 30upx;
			border-bottom: 1upx solid #eee;

			.tab-item {
				flex: 1;
				text-align: center;
				font-size: 26upx;
				color: #666;
				padding: 10upx 0;

				&.active {
					color: #ff4d4f;
					font-weight: bold;
					position: relative;

					&::after {
						content: '';
						position: absolute;
						bottom: -20upx;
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

		.detail-content {
			padding: 20upx 30upx;
		}
	}

	.bottom-action-bar {
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		height: 100upx;
		background-color: #fff;
		display: flex;
		align-items: center;
		padding: 0 20upx;
		border-top: 1upx solid #eee;
		z-index: 100;

		.action-item {
			display: flex;
			flex-direction: column;
			align-items: center;
			justify-content: center;
			width: 100upx;
			height: 100%;

			.action-icon {
				width: 40upx;
				height: 40upx;
				margin-bottom: 5upx;
			}

			.action-text {
				font-size: 20upx;
				color: #666;
			}
		}

		.main-actions {
			flex: 1;
			display: flex;
			margin-left: 20upx;

			.action-btn {
				flex: 1;
				height: 80upx;
				display: flex;
				align-items: center;
				justify-content: center;
				font-size: 28upx;
				color: #fff;
				border-radius: 40upx;

				&.add-cart {
					background: linear-gradient(135deg, #fa8c16 0%, #ff7875 100%);
					margin-right: 15upx;

					&.disabled {
						background: #ccc;
					}
				}

				&.buy-now {
					background: linear-gradient(135deg, #ff4d4f 0%, #cf1322 100%);

					&.disabled {
						background: #ccc;
					}

					&.coming {
						background: linear-gradient(135deg, #1890ff 0%, #40a9ff 100%);
					}
				}
			}
		}
	}
</style>
