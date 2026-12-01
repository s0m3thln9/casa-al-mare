<script setup lang="ts">
import { fetchCdekDelivery, resolveCdekDeliveryTypes } from "~/stores/order"
import type { DeliveryType, OrderState } from "~/stores/order"

useHead({
  title: "Оформление заказа - CASA AL MARE",
})

interface CheckOrderStatusResponse {
  success: boolean
  status?: number
  order?: OrderState
  error?: string
  orderId?: number
  cart?: Record<string, CartItem>
}

const route = useRoute()
const orderId = parseInt(route.params.id as string)

const userStore = useUserStore()
const orderStore = useOrderStore()
const authStore = useAuthStore()
const catalogStore = useCatalogStore()

const localIsPaymentSuccessful = ref<boolean | null>(null)
const localShowErrorPaymentMethod = ref<boolean>(false)
const localPaymentError = ref("")
const localIsLoadingPayment = ref<boolean>(false)
const loadedOrder = ref<OrderState | null>(null)
const savedCartQuantities = shallowRef(new Map<string, number>())
const savedSubtotal = ref(0)
const localSelectedDeliveryType = shallowRef<DeliveryType | null>(null)
const isLoadingDeliveryQuote = ref(false)

const localCartItems = ref<CartItem[]>([])
const localDeliveryMethod = computed(() => loadedOrder.value?.deliveryMethod ?? null)
const localPaymentMethod = ref<string | null>(null)
const localPointsToUse = ref<number>(0)
const localSelectedCertificates = ref<string[]>([])
const localTotalSum = computed(() =>
  localCartItems.value.reduce((sum, item) => sum + item.price * item.count, 0),
)
const localSubtotalChanged = computed(() => localTotalSum.value !== savedSubtotal.value)
const localCartEdited = computed(() =>
  localCartItems.value.length !== savedCartQuantities.value.size ||
  localCartItems.value.some((item) => item.count !== savedCartQuantities.value.get(item.key)),
)
const orderPriceFormatter = new Intl.NumberFormat("ru-RU", {
  minimumFractionDigits: 2,
  maximumFractionDigits: 2,
})

function formatOrderPrice(value: number) {
  if (Number.isInteger(value)) return orderStore.priceFormatter(value)
  return orderPriceFormatter.format(value) + " ₽"
}

const localCartDetailed = computed(() => {
  return localCartItems.value
    .map((cartItem) => {
      const isCertificate = cartItem.id === -1

      if (isCertificate) {
        const imagesArray = Object.values(cartItem.images).filter((img) => img)
        return {
          key: cartItem.key,
          id: cartItem.id,
          count: cartItem.count,
          name: cartItem.name,
          images: imagesArray,
          price: cartItem.price,
          oldPrice: cartItem.oldPrice,
          certificateType: cartItem.certificateType || cartItem.options?.certificateType,
          deliveryMethod: cartItem.deliveryMethod || cartItem.options?.deliveryMethod,
          recipientEmail: cartItem.recipientEmail || cartItem.options?.recipientEmail,
          recipientName: cartItem.recipientName || cartItem.options?.recipientName,
          recipientPhone: cartItem.recipientPhone || cartItem.options?.recipientPhone,
          deliveryDetails: cartItem.deliveryDetails || cartItem.options?.deliveryDetails,
          vector: "certificate",
          isCertificate: true,
        }
      }

      if (!cartItem.variant) return null
      const size = cartItem.variant
      const colorName = cartItem.colorName || "Цвет не указан"
      const imagesArray = Object.values(cartItem.images).filter((img) => img)
      return {
        key: cartItem.key,
        id: cartItem.id,
        vector: cartItem.variant,
        count: cartItem.count,
        name: cartItem.name,
        color: colorName,
        images: imagesArray,
        size,
        price: cartItem.price,
        oldPrice: cartItem.oldPrice,
        isCertificate: false,
        isGame: cartItem.variant === "NS"
      }
    })
    .filter(Boolean)
})

const localIsPvzDelivery = computed(() => localDeliveryMethod.value === "pvz")
const localIsCourierDelivery = computed(() =>
  localSelectedDeliveryType.value != null && !localIsPvzDelivery.value && !localSelectedDeliveryType.value.noAddress,
)
const localIsOnlyDeliveryPayment = computed(() => localSelectedDeliveryType.value?.onlyDel === true)
const needsNewDeliveryQuote = computed(() =>
  !!localDeliveryMethod.value && (localSubtotalChanged.value || loadedOrder.value?.deliveryCost == null),
)
const localDeliveryQuoteMissing = computed(() =>
  !!localDeliveryMethod.value && !localSelectedDeliveryType.value,
)
const localDeliveryCost = computed(() => {
  if (!needsNewDeliveryQuote.value) return loadedOrder.value?.deliveryCost ?? 0
  if (localGoodsSum.value > 0 && localTotalSum.value >= 20000) return 0

  const savedPvzPrice = loadedOrder.value?.pvz?.price
  if (!localSubtotalChanged.value && localIsPvzDelivery.value && typeof savedPvzPrice === "number") {
    return savedPvzPrice
  }
  return localSelectedDeliveryType.value?.cost ?? 0
})

function localDecrementQuantity(key: string) {
  const item = localCartItems.value.find((i) => i.key === key)
  if (!item) return
  if (item && item.count > 1) {
    item.count--
  }
}

function localIncrementQuantity(key: string) {
  const item = localCartItems.value.find((i) => i.key === key)
  if (!item) return
  if (item) {
    item.count++
  }
}

const retryButtonLabel = computed(() =>
  localIsOnlyDeliveryPayment.value && localDeliveryCost.value === 0
    ? "Оформить заказ"
    : "Оплатить заказ"
)

function localRemoveItemFromCart(key: string) {
  localCartItems.value = localCartItems.value.filter((item) => item.key !== key)
}

const navigateToItem = async (itemId: number) => {
  if (catalogStore.items.length === 0) {
    await catalogStore.loadItems()
  }
  const item = catalogStore.getItemById(itemId)
  const fullAlias = item?.alias || String(itemId)
  const itemLink = `/product/${fullAlias}/`
  try {
    await navigateTo(itemLink)
  } catch (error) {
    console.error("Navigation error:", error)
  }
}

const localGoodsSum = computed(() => {
  return localCartItems.value.reduce((sum, cartItem) => {
    if (cartItem.id === -1) return sum
    return sum + cartItem.price * cartItem.count
  }, 0)
})

const localCertsInCartSum = computed(() => {
  return localTotalSum.value - localGoodsSum.value
})

const localTotalOldSum = computed(() => {
  return localCartItems.value.reduce((sum, cartItem) => {
    const oldPrice = cartItem.oldPrice > 0 ? cartItem.oldPrice : cartItem.price
    return sum + oldPrice * cartItem.count
  }, 0)
})

const localFinalPrice = computed(() => {
  if (localIsOnlyDeliveryPayment.value) return Math.max(localDeliveryCost.value, 0.01)

  let price = Math.max(localGoodsSum.value - Math.max(localPointsToUse.value, 0), 0)
  const certificates = userStore.user?.certificates
  if (authStore.isAuth && certificates) {
    const certDiscount = localSelectedCertificates.value.reduce((sum, code) => {
      const cert = certificates.find((candidate) => candidate.code === code)
      return sum + (cert?.value_now ?? 0)
    }, 0)
    price -= Math.min(certDiscount, price)
  }

  const total = price + localDeliveryCost.value + localCertsInCartSum.value
  return Math.max(Math.round(total * 100) / 100, 0.01)
})

watch([loadedOrder, localTotalSum], async ([order, subtotal], _, onCleanup) => {
  localSelectedDeliveryType.value = null
  isLoadingDeliveryQuote.value = false
  if (!order?.city?.fias || !order.deliveryMethod) return

  let cancelled = false
  onCleanup(() => { cancelled = true })
  isLoadingDeliveryQuote.value = true
  try {
    const data = await fetchCdekDelivery(order.city, subtotal)
    if (!cancelled) {
      const types = resolveCdekDeliveryTypes(data)
      localSelectedDeliveryType.value = types.find((type) => type.id === order.deliveryMethod) ?? null
    }
  } catch (error) {
    if (!cancelled) console.error("Ошибка загрузки тарифа доставки:", error)
  } finally {
    if (!cancelled) isLoadingDeliveryQuote.value = false
  }
})

function normalizeAddress(address: OrderState["currentAddress"]): string {
  if (!address) return ""
  if (Array.isArray(address)) {
    return address.filter(Boolean).join(", ")
  }
  return address
}

onMounted(async () => {
  if (!orderId) {
    await navigateTo("/order/")
    return
  }

  await orderStore.loadPaymentMethods()
  await orderStore.loadUserData()
  await orderStore.loadOrderState()
  await userStore.fetchUser()

  const token = await userStore.loadToken()
  if (!token) {
    localIsPaymentSuccessful.value = false
    orderStore.resetOrder()
    return
  }

  try {
    const data = await $fetch<CheckOrderStatusResponse>(
      "https://back.casaalmare.com/api/checkOrderStatus",
      {
        method: "POST",
        body: { token, orderId },
      }
    )

    if (data) {
      localIsPaymentSuccessful.value = (data.status ?? 0) > 0

      if (data.status === 1 || data.status === 2) {
        orderStore.resetOrder()
      }

      let cartData = data.cart
      if (!cartData && data.order?.cart) {
        cartData = data.order.cart
      }

      if (data.order) {
        localCartItems.value = cartData ? orderStore.parseCart(cartData) : []
        savedCartQuantities.value = new Map(localCartItems.value.map((item) => [item.key, item.count]))
        savedSubtotal.value = localTotalSum.value
        loadedOrder.value = data.order
        localPaymentMethod.value = data.order.paymentMethod || null
        localPointsToUse.value = data.order.points || 0
        localSelectedCertificates.value = data.order.certificates || []
      } else {
        localIsPaymentSuccessful.value = false
        orderStore.resetOrder()
      }
    } else {
      localIsPaymentSuccessful.value = false
      orderStore.resetOrder()
    }
  } catch (error) {
    console.error("Ошибка проверки статуса заказа:", error)
    localIsPaymentSuccessful.value = false
    orderStore.resetOrder()
  } finally {
    await userStore.fetchUser()
  }
})

watch(
  [localPaymentMethod, localCartItems],
  ([newMethod]) => {
    localPaymentError.value = ""
    if (newMethod) localShowErrorPaymentMethod.value = false
  },
  { deep: true },
)

async function handleRetryPay(): Promise<void> {
  if (localIsLoadingPayment.value || isLoadingDeliveryQuote.value || localDeliveryQuoteMissing.value) return

  if (localCartItems.value.length === 0) return

  const order = loadedOrder.value
  if (localIsPaymentSuccessful.value !== false || !order) return

  localPaymentError.value = ""

  if (!authStore.isAuth) {
    if (orderStore.isGuestAuthStep) {
      if (!orderStore.guestSmsCode) {
        orderStore.guestAuthError = "Введите код из SMS"
        orderStore.showGuestAuthError = true
        return
      }
    } else {
      orderStore.showErrorAuth = true
      return
    }
  }

  if (!order.city) {
    orderStore.showErrorDeliveryMethod = true
    return
  }

  if (!localDeliveryMethod.value) {
    orderStore.showErrorDeliveryMethod = true
    return
  }

  if (localIsCourierDelivery.value) {
    const address = normalizeAddress(order.currentAddress)
    if (!address) {
      orderStore.showErrorDeliveryMethod = true
      return
    }
    if (address === "Новый адрес") {
      orderStore.showErrorDeliveryMethod = true
      orderStore.errorDeliveryMethod = "Выберите адрес доставки"
      return
    }
  }

  if (localIsPvzDelivery.value) {
    if (!order.pvz) {
      orderStore.showErrorDeliveryMethod = true
      orderStore.errorDeliveryMethod = "Выберите пункт выдачи СДЭК"
      return
    }
  }

  if (localPaymentMethod.value === null) {
    localShowErrorPaymentMethod.value = true
    return
  }

  localIsLoadingPayment.value = true
  orderStore.isLoadingPayment = true

  try {
    const paymentData = await orderStore.getPaymentData({
      orderId,
      paymentMethod: localPaymentMethod.value,
      onlyDeliveryAmount: localIsOnlyDeliveryPayment.value ? localFinalPrice.value : null,
    })
    if (!paymentData || !paymentData.success) {
      localPaymentError.value = "Не удалось получить данные для оплаты. Повторите попытку."
      localIsLoadingPayment.value = false
      orderStore.isLoadingPayment = false
      return
    }

    const payData = paymentData.data
    const serverAmount = payData?.amount
    const requiresServerAmount = paymentData.type === "widget" || localCartEdited.value
    if (
      (requiresServerAmount && typeof serverAmount !== "number") ||
      (typeof serverAmount === "number" &&
        (serverAmount <= 0 || Math.round(serverAmount * 100) !== Math.round(localFinalPrice.value * 100)))
    ) {
      localPaymentError.value = localCartEdited.value
        ? "Сервер не подтвердил сумму изменённого заказа. Проверьте заказ в корзине."
        : "Сумма платежа отличается от итога заказа. Обновите страницу и повторите попытку."
      localIsLoadingPayment.value = false
      orderStore.isLoadingPayment = false
      return
    }

    if (import.meta.client) {
      window.dataLayer = window.dataLayer || []
      dataLayer.push({
        event: "purchase",
        ecommerce: {
          transaction_id: orderId.toString(),
          value: String(serverAmount ?? localFinalPrice.value),
          shipping: localDeliveryCost.value.toString(),
          currency: "RUB",
          items: localCartItems.value.map((item) => ({
            item_name: item.name || "Название товара",
            item_id: item.id.toString(),
            price: item.price,
            item_category: item.parents?.[0]?.name || "Категория товара",
            item_variant: item.variant,
            quantity: item.count
          }))
        }
      })
    }

    if (paymentData.type === "widget" && payData) {
      if (orderStore.isWidgetOpen) {
        console.warn("Виджет уже открыт, игнорируем повторный вызов")
        localIsLoadingPayment.value = false
        orderStore.isLoadingPayment = false
        return
      }

      orderStore.isWidgetOpen = true

      if (!window.cp) {
        const script = document.createElement("script")
        script.src = "https://widget.cloudpayments.ru/bundles/cloudpayments.js"
        script.async = true
        document.head.appendChild(script)
        await new Promise((resolve) => {
          script.onload = resolve
        })
      }

      const widget = new window.cp.CloudPayments()
      widget.pay("charge", payData, {
        onSuccess: () => {
          localIsPaymentSuccessful.value = true
        },
        onFail: () => {
          localIsLoadingPayment.value = false
          orderStore.isLoadingPayment = false
          orderStore.isWidgetOpen = false
        },
        onComplete: async (paymentResult) => {
          localIsLoadingPayment.value = false
          orderStore.isLoadingPayment = false
          orderStore.isWidgetOpen = false

          if (paymentResult?.success && paymentResult.code === 0) {
            await navigateTo(paymentData.link)
          } else {
            localIsPaymentSuccessful.value = false
          }
        },
      })
    } else {
      await navigateTo(paymentData.link, { external: paymentData.external })
      localIsLoadingPayment.value = false
      orderStore.isLoadingPayment = false
    }
  } catch (error) {
    console.error("Ошибка при оплате:", error)
    localIsLoadingPayment.value = false
    orderStore.isLoadingPayment = false
    orderStore.isWidgetOpen = false
  }
}
</script>

<template>
  <main class="font-[Manrope] bg-[#FFFFFA] text-[#211D1D] flex justify-start items-center pt-8 pb-8 flex-col">
    <div class="mt-8 flex max-w-[1264px] flex-col px-2 sm:px-0 sm:flex-row h-fit w-full gap-12">
      <div
        class="p-10 flex flex-col gap-12 w-full max-w-[652px] rounded-4xl border-[0.7px] border-[#BBB8B6] h-fit"
        :class="localIsPaymentSuccessful && 'bg-[#F9F6EC]'"
      >
        <div v-if="localIsPaymentSuccessful">
          <h2 class="font-[Inter] text-[17px] text-[#211D1D] uppercase">Благодарим Вас за заказ №{{ orderId }}!</h2>
          <p class="font-[Manrope] text-sm text-[#211D1D] font-light">
            Мы уже проверяем ваш платеж и в течение 30 минут информация появится в вашем личном кабинете
          </p>
          <p class="font-[Manrope] text-sm text-[#211D1D] font-light">
            В случае возникновения вопросов свяжитесь с нами, пожалуйста, написав на почту <a href="mailto:clients@casaalmare.com">clients@casaalmare.com</a> или по
            телефону <a href="tel:+74950040494">+7 (495) 004-04-94</a>
          </p>
        </div>
        <div v-else>
          <h2 class="font-[Inter] text-[17px] text-[#E29650] uppercase">Оплата заказа не прошла</h2>
          <p class="font-[Manrope] text-sm text-[#211D1D] font-light">
            При оплате картами может возникать задержка до 5-ти минут. Если оплата была проведена, то она обязательно
            будет принята и обработана.
          </p>
          <p class="font-[Manrope] text-sm text-[#211D1D] font-light">
            Если вы отменили оплату, можете оплатить через личный кабинет, или изменить заказ.
          </p>
        </div>
      </div>

      <div class="p-8 w-full max-w-[564px] h-fit rounded-lg border-[0.7px] border-[#BBB8B6]">
        <div v-if="localIsPaymentSuccessful">
          <h2 class="font-[Inter] text-[17px] text-[#211D1D] uppercase">заказанные товары</h2>
          <div
            v-if="localCartDetailed.length > 0"
            class="flex flex-col gap-6 mt-8"
          >
            <div
              v-for="(item, index) in localCartDetailed"
              :key="index"
              class="flex items-center justify-between w-full"
            >
              <div
                v-if="item"
                class="flex items-center gap-2"
              >
                <img
                  :src="(item.certificateType === 'Физический' ?
                      '/cert.jpg' :
                      item?.images ?
                      item?.images[0] : '') || ''"
                  alt="order-img"
                  width="57"
                  height="72"
                  class="rounded-2xl border-[0.5px] border-[#211D1D]"
                >
                <div class="flex flex-col gap-1">
                  <span
                    class="font-light text-sm text-[#414141] cursor-pointer"
                    @click="navigateToItem(item.id)"
                  >
                    {{ item.name }}
                  </span>
                  <span class="font-light text-[13px]">
                    <template v-if="!item.isCertificate && !item.isGame">
                      Размер: {{ item.size }} <span class="ml-1">Цвет: {{ item.color }}</span>
                    </template>
                    <template v-else-if="!item.isGame"
                    >Кому: {{ item.recipientName }}
                      <span class="ml-1">Тип: {{ item.certificateType }}</span></template
                    >
                  </span>
                  <span class="text-xs text-[#414141]">
                    {{ orderStore.priceFormatter(item.price) }}
                    <span class="font-light text-[#606060] ml-1">за шт.</span>
                  </span>
                </div>
              </div>
              <div
                v-if="item"
                class="flex flex-col items-end gap-4"
              >
                <div class="flex items-center gap-2">
                  <div class="py-1 px-3 flex gap-1 rounded-xl border-[0.7px] border-[#211D1D] text-xs font-light">
                    {{ item.count }}
                  </div>
                </div>
                <span class="text-xs font-light">
                  {{ orderStore.priceFormatter(item.price * item.count) }}
                  <span
                    v-if="item.oldPrice > 0"
                    class="line-through ml-1"
                  >{{ orderStore.priceFormatter(item.oldPrice * item.count) }}</span
                  >
                </span>
              </div>
            </div>
          </div>
          <div
            v-else
            class="mt-8"
          >
            <p class="font-light text-sm text-[#414141]">Товары успешно заказаны и отправлены.</p>
          </div>
        </div>
        <div v-else>
          <div
            v-if="localCartDetailed.length > 0"
            class="flex flex-col gap-6 mt-8"
          >
            <div
              v-for="(item, index) in localCartDetailed"
              :key="index"
              class="flex items-center justify-between w-full"
            >
              <div
                v-if="item"
                class="flex items-center gap-2"
              >
                <img
                  :src="(item.certificateType === 'Физический' ?
                      '/cert.jpg' :
                      item?.images ?
                      item?.images[0] : '') || ''"
                  alt="order-img"
                  width="57"
                  height="72"
                  class="rounded-2xl border-[0.5px] border-[#211D1D]"
                >
                <div class="flex flex-col gap-1">
                  <span
                    class="font-light text-sm text-[#414141] cursor-pointer"
                    @click="navigateToItem(item.id)"
                  >
                    {{ item.name }}
                  </span>
                  <span class="font-light text-[13px]">
                    <template v-if="!item.isCertificate && !item.isGame">
                      Размер: {{ item.size }} <span class="ml-1">Цвет: {{ item.color }}</span>
                    </template>
                    <template v-else-if="!item.isGame"
                    >Кому: {{ item.recipientName }}
                      <span class="ml-1">Тип: {{ item.certificateType }}</span></template
                    >
                  </span>
                  <span class="text-xs text-[#414141]">
                    {{ orderStore.priceFormatter(item.price) }}
                    <span class="font-light text-[#606060] ml-1">за шт.</span>
                  </span>
                </div>
              </div>
              <div
                v-if="item"
                class="flex flex-col items-end gap-4"
              >
                <div class="flex items-center gap-2">
                  <div
                    class="py-1 px-2 flex gap-1 rounded-xl border-[0.7px] border-[#211D1D] text-xs font-light"
                    :class="item.isCertificate && 'px-2.5'"
                  >
                    <button
                      v-if="!item.isCertificate"
                      class="w-4 h-4 flex items-center justify-center cursor-pointer"
                      :disabled="localIsLoadingPayment"
                      @click="localDecrementQuantity(item.key)"
                    >
                      <div class="minus-icon" />
                    </button>
                    {{ item.count }}
                    <button
                      v-if="!item.isCertificate"
                      class="w-4 h-4 flex items-center justify-center cursor-pointer"
                      :disabled="localIsLoadingPayment"
                      @click="localIncrementQuantity(item.key)"
                    >
                      <div class="plus-icon" />
                    </button>
                  </div>
                  <button
                    class="w-6 h-6 flex items-center justify-center cursor-pointer"
                    :disabled="localIsLoadingPayment"
                    @click="localRemoveItemFromCart(item.key)"
                  >
                    <div class="x-icon" />
                  </button>
                </div>
                <span class="text-xs font-light">
                  {{ orderStore.priceFormatter(item.price * item.count) }}
                  <span
                    v-if="item.oldPrice > 0"
                    class="line-through ml-1"
                  >{{ orderStore.priceFormatter(item.oldPrice * item.count) }}</span
                  >
                </span>
              </div>
            </div>
          </div>
          <div
            v-else
            class="mt-8"
          >
            <p class="font-light text-sm text-[#414141]">Корзина пуста. Перейдите к оформлению нового заказа.</p>
          </div>

        </div>

        <div
          v-if="loadedOrder && localCartItems.length > 0"
          class="flex flex-col gap-2 text-sm font-light mt-8 sm:pt-4 sm:border-t sm:border-[#F9F6EC]"
        >
          <div class="flex items-center justify-between gap-2">
            <span>Стоимость товаров:</span>
            <span class="flex items-center gap-2">
              {{ formatOrderPrice(localTotalSum) }}
              <span
                v-if="localTotalOldSum > localTotalSum"
                class="font-extralight line-through"
              >{{ formatOrderPrice(localTotalOldSum) }}</span>
            </span>
          </div>
          <div class="flex items-center justify-between gap-2">
            <span>Доставка:</span>
            <span v-if="needsNewDeliveryQuote && isLoadingDeliveryQuote">Рассчитываем…</span>
            <span v-else-if="needsNewDeliveryQuote && localDeliveryQuoteMissing">Тариф недоступен</span>
            <span v-else>{{ formatOrderPrice(localDeliveryCost) }}</span>
          </div>
          <div
            v-if="!needsNewDeliveryQuote || (!isLoadingDeliveryQuote && !localDeliveryQuoteMissing)"
            class="flex items-center justify-between gap-2 font-normal"
          >
            <span>
              Итого:
              <span v-if="localIsOnlyDeliveryPayment && localDeliveryCost > 0" class="text-xs text-[#8C8785] ml-1">
                (Оплата только доставки)
              </span>
            </span>
            <span class="flex items-center gap-2">
              <template v-if="localIsOnlyDeliveryPayment && localDeliveryCost === 0">После примерки</template>
              <template v-else>{{ formatOrderPrice(localFinalPrice) }}</template>
              <span
                v-if="!localIsOnlyDeliveryPayment && localTotalSum + localDeliveryCost > localFinalPrice"
                class="font-extralight line-through"
              >{{ formatOrderPrice(localTotalSum + localDeliveryCost) }}</span>
            </span>
          </div>
        </div>

        <template v-if="!localIsPaymentSuccessful">
          <AppTooltip
            text="Выберите способ оплаты"
            type="error"
            :show="localShowErrorPaymentMethod"
            @update:show="(value) => (localShowErrorPaymentMethod = value)"
          >
            <div class="relative flex flex-col gap-6 mt-8">
              <span class="font-light text-sm">Способ оплаты</span>
              <div class="flex flex-col gap-4">
                <AppCheckbox
                  v-for="method in orderStore.paymentMethods"
                  :key="method.id"
                  v-model="localPaymentMethod"
                  size="S"
                  :label="method.name"
                  :value="method.id"
                  :disabled="localIsLoadingPayment"
                />
              </div>
            </div>
          </AppTooltip>
          <AppButton
            class="w-full mt-8"
            :content="retryButtonLabel"
            :disabled="localIsLoadingPayment || localCartItems.length === 0 || isLoadingDeliveryQuote || localDeliveryQuoteMissing"
            @click="handleRetryPay"
          />
          <p v-if="localPaymentError" role="alert" class="mt-2 text-sm text-[#A13D32]">{{ localPaymentError }}</p>
          <p
            v-else-if="loadedOrder && localDeliveryQuoteMissing && !isLoadingDeliveryQuote"
            role="status"
            class="mt-2 text-sm text-[#A13D32]"
          >Не удалось проверить тариф доставки. Обновите страницу.</p>
        </template>
      </div>
    </div>
  </main>
</template>

<style scoped>
.collapsible-div {
  transition-property: max-height, opacity;
}

.minus-icon {
  background-image: url("/minus.svg");
  background-size: contain;
  background-repeat: no-repeat;
  width: 100%;
  height: 100%;
  background-position: center;
}

.plus-icon {
  background-image: url("/plus.svg");
  background-size: contain;
  background-repeat: no-repeat;
  width: 100%;
  height: 100%;
  background-position: center;
}
.x-icon {
  background-image: url("/x.svg");
  background-size: contain;
  background-repeat: no-repeat;
  width: 100%;
  height: 100%;
  background-position: center;
}
.arrow-icon {
  background-image: url("/order-arrow.svg");
  background-size: contain;
  background-repeat: no-repeat;
  width: 100%;
  height: 100%;
  background-position: center;
}
.arrow-icon.rotate-180 {
  transform: rotate(180deg);
}
</style>